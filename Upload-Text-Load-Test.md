One of the most important parts of our application is allowing users to upload artwork they create. In order to test this functionality, we built a loadtest to simulate a user getting a page, waiting a few seconds, then perform a GraphQL mutation to upload a short string of text. The loadtest is found in [textUpload.js](https://github.com/scalableinternetservices/wanderlust/blob/19bb4d2b4cebfcf4e8240d15192a99cbd519872e/server/src/loadtest/textUpload.js)

Initially, the results were not good at all. In addition to huge amounts of latency, as seen in honeycomb.io
<p align="center">
<img src="https://storage.googleapis.com/wanderlust-image-bucket/Screen%20Shot%202020-11-25%20at%201.56.53%20PM.png" width="50%"/>
</p>
many of the requests were giving errors, stating that "Column 'creatorId' cannot be null", which was not captured on honeycomb.io, due to GraphQL returning a 200 status code and encoding the error in the body, which was not tracked. Upon investigation, much of this latency appears due to the database queries which were executed for each request. Looking at a trace of one of the inputs, we see no less than 38 database queries being made (!!!)

<p align="center">
<img src="https://storage.googleapis.com/wanderlust-image-bucket/Screen%20Shot%202020-11-23%20at%206.00.07%20PM.png" width="50%"/>
</p>

One of the first issues is one of both performance and correctness. Initially, the server queried the database to find a user matching the token passed in, and add that to the context. However, the graphql endpoint also made a lookup into the database for a user with the given ID, which meant that not only was the graphql endpoint querying the same data twice from the database, it was also permitting users to impersonate others! Not good!. In order to fix that, we applied the relatively small change replacing
```typescript
const creator = await User.findOne({ where: { id: creatorId } })
if (!creator) {
  return false
}
```
with 
```typescript
if (!_ctx.user || creatorId !== _ctx.user.id) return false
```
This change meant that we now have to include authentication with our load test, applying a `x-authtoken` header.

Alas, after this modification, there was no real change in the performance, as we hadn't actually been passing an auth token previously, meaning the double request we fixed wasn't actually occurring with our unauthenticated requests. Time to dive into other issues. 

Our next area of interest is a series of long, slow queries which all are performing the query
```sql
UPDATE `art` SET `creatorId` = ? WHERE `id` = ?
```
Looking at the code, it would appear this is a response to the code updating the creator's list of art created,
```typescript
creator.artworkCreated.push(newArt)
```
This change, when committed to the database is being handled naively by the ORM, it appears. It seems to be causing all these queries to happen, synching the `art` and `user` tables. However, this isn't actually needed, since by creating the new art with authenticated creator, then pushing that art only to the database, the creator is implicitly updated through the one-to-many nature of the relationship between authors and artwork. Therefore, we'll attempt to remove the lines
```typescript 
creator.artworkCreated.push(newArt)
// ...
await creator.save()
```

Success!! After running the updated program, our program has a much more friendly heatmap, with a worst P95 of about 12 seconds, still an unacceptable number, but far better than before. 
<p align="center">
<img src="https://storage.googleapis.com/wanderlust-image-bucket/Screen%20Shot%202020-11-23%20at%2010.34.20%20PM.png" width="50%"/>
</p>
Additionally, every request is now returning a success. It would appear the failed requests before were due to a synchronization issue between the database and server, since the `creator.save()` seemed to be sometimes out-of-sync with the next request incoming. Now, it's time to address some other remaining latency in each request. As can be seen in the below image, our requests are now seemingly 2 requests at the beginning, a gap, then 4 more requests afterward. 
<p align="center">
<img src="https://storage.googleapis.com/wanderlust-image-bucket/Screen%20Shot%202020-11-23%20at%2010.19.28%20PM.png" width="50%"/>
</p>
Looking at the code and the contents of these queries, we can piece together what is happening. At the beginning, the two requests are fetching the user context. The 4 queries at the end are a transaction, and pieced together are

```sql
START TRANSACTION;
INSERT INTO `art`(`id`, `name`, `createdAt`, `uri`, `type`, `numReports`, `creatorId`, `locationLat`, `locationLng`) VALUES (DEFAULT, ?, DEFAULT, ?, ?, ?, ?, ?, ?);
SELECT `Art`.`id` AS `Art_id`, `Art`.`createdAt` AS `Art_createdAt`, `Art`.`numReports` AS `Art_numReports` FROM `art` `Art` WHERE `Art`.`id` = ?;
COMMIT;
```
These queries create the new artwork, then get the same artwork out to return to the server, all wrapped in a transaction. However, by the design of our GraphQL schema, the `addArt` mutation only returns success or failure, so getting the result back from the database is superfluous. We can attempt to remove this returning by using a `reload: false` flag. With that removed, since MySQL automatically does isolation for single statements, we can also remove transactions. This changes
```typescript
// from
await newArt.save()
// to
await newArt.save({ reload: false, transaction: false })
```
With this change, our heatmap appears a bit more flat at the start, as the number of clients ramp up, but again goes up to a high 12 second value. 

However, looking at a single trace, we see that now there is a large gap between our first query and the second query. This is likely where the upload to the S3 bucket is occurring. In order to check this, we will create a custom beeline span
```typescript
const span = beeline.startSpan({
  name: 's3',
})
// Upload...
beeline.finishSpan(span)
```
<p align="center">
<img src="https://storage.googleapis.com/wanderlust-image-bucket/Screen%20Shot%202020-11-23%20at%2010.40.23%20PM.png" width="50%"/>
</p>
As we can see, now a large amount of our time is spent uploading to the S3 bucket. Upwards of 3 seconds in some cases! It shouldn't be the case that a small, < 1kb file takes 3 seconds to upload! One of the major slowdowns here is the network bottlenecks. This testing is being done on a laptop, using a wireless connection. Packet loss and the number of hops from this location (Los Angeles) to Amazon's S3 servers in Oregon are likely causing delays here. This is a scaling issue which may go away once the server is colocated in an AWS datacenter. In order to check this issue, we deployed the code to AWS and ran the same load test. As seen below, our results are much improved
<p align="center">
<img src="https://storage.googleapis.com/wanderlust-image-bucket/Screen%20Shot%202020-11-25%20at%201.36.31%20PM.png" width="50%"/>
</p>
Our maximum latency with 50 concurrent users sustained for 1 minute was less than 1.5 seconds. This improvement came mainly from the greatly reduced latency with the S3 bucket, as seen in a sample trace
<p align="center">
<img src="https://storage.googleapis.com/wanderlust-image-bucket/Screen%20Shot%202020-11-25%20at%201.36.53%20PM.png" width="50%"/>
</p>

Still to do (but probably in another load test):
- Reduce the joins that must occur to load a user
- Use some non-database tokens, such as signed JWTs to get the context faster for a user