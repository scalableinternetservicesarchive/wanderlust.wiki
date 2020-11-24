One of the most important parts of our application is allowing users to upload artwork they create. In order to test this functionality, we built a loadtest to simulate a user getting a page, waiting a few seconds, then perform a GraphQL mutation to upload a short string of text. The loadtest is found in [textUpload.js](https://github.com/scalableinternetservices/wanderlust/tree/up-load-test/server/src/loadtest/textUpload.js)

Initially, the results were not good at all. In addition to huge amounts of latency, as seen in honeycomb.io
*insert image here*
many of the requests were giving errors, stating that "Column 'creatorId' cannot be null", which was not captured on honeycomb.io, due to GraphQL returning a 200 status code and encoding the error in the body, which was not tracked. Upon investigation, much of this latency appears due to the database queries which were executed for each request. Looking at a trace of one of the inputs, we see no less than 38 database queries being made (!!!)

*insert image here*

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

*insert image here*

Additionally, every request is now returning a success. It would appear the failed requests before were due to a synchronization issue between the database and server, since the `creator.save()` seemed to be sometimes out-of-sync with the next request incoming. Now, it's time to address some other remaining latency in each request. As can be seen in the below image, our requests are now seemingly 2 requests at the beginning, a gap, then 4 more requests afterward. 

*insert image here*

Looking at the code and the contents of these queries, we can piece together what is happening. At the beginning, the two requests are fetching the user context. The 4 queries at the end are a transaction, and pieced together are
```sql
START TRANSACTION;
INSERT INTO `art`(`id`, `name`, `createdAt`, `uri`, `type`, `numReports`, `creatorId`, `locationLat`, `locationLng`) VALUES (DEFAULT, ?, DEFAULT, ?, ?, ?, ?, ?, ?);
SELECT `Art`.`id` AS `Art_id`, `Art`.`createdAt` AS `Art_createdAt`, `Art`.`numReports` AS `Art_numReports` FROM `art` `Art` WHERE `Art`.`id` = ?;
COMMIT;
```
These queries create the new artwork, then get the same artwork out to return to the server, all wrapped in a transaction. However, by the design of our GraphQL schema, the `addArt` mutation only returns success or failure, so getting the result back from the database is superfluous. We can attempt to remove this returning, and hopefully eliminate the transaction by changing the line committing the changes
```typescript
// from
await newArt.save()
// to
await newArt.save({ reload: false })
```
