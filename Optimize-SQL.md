# Optimize SQL

One major area of optimization that remains is improving query performance. The majority of most traces is now taken up with querying the database, so it makes sense to test the performance of the actual query execution. In order to do this, we need a bit more data, so I wrote a script to generate random artwork and users within an area and create a migration from those data. For this test, I created roughly 100,000 users and 300,000 pieces of art spread over a circular area with radius 1 degree (~70 miles). Running our load test to get the nearby pieces of art, adjusted to 50 uses gives us our first results:

<p align="center">
<img src="./assets/OptimizeSQL/initial-heatmap.png" width="50%"/>
</p>

[honeycomb](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/6FJHDXecbKp)

We see here a very poor performance compared to our test with just a few data points, roughly a 5x slow down, indicating our database is not scaling well with the amount of data. In order to fix this, we look at a single trace.

<p align="center">
<img src="./assets/OptimizeSQL/initial-trace.png" width="50%"/>
</p>

[honeycomb](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/6FJHDXecbKp/trace/tjyrjhUhsee)

This trace shows that our query is taking almost 20 seconds to execute! Looking at the honeycomb data, we see the offending query is
```sql
SELECT `art`.`id` AS `art_id`, 
  `art`.`name` AS `art_name`, 
  `art`.`createdAt` AS `art_createdAt`, 
  `art`.`uri` AS `art_uri`, 
  `art`.`type` AS `art_type`, 
  `art`.`numReports` AS `art_numReports`, 
  `art`.`creatorId` AS `art_creatorId`, 
  `art`.`locationLat` AS `art_locationLat`, 
  `art`.`locationLng` AS `art_locationLng` 
FROM `art` `art` 
WHERE (abs(`art`.`locationLat` - ?) < 0.02) AND (abs(`art`.`locationLng` - ?) < 0.02)
```
Running this with `EXPLAIN ANALYZE` and a sample value of 34.0156 and -118.503 (our center of generated artwork) for the parameterized latitude and longitude yields
| -> Filter: ((abs((art.locationLat - 34.0156)) < 0.02) and (abs((art.locationLng - <cache>(-(118.503)))) < 0.02))  (cost=30022.20 rows=292932) (actual time=0.179..7232.685 rows=161 loops=1)

    -> Table scan on art  (cost=30022.20 rows=292932) (actual time=0.131..3679.721 rows=295799 loops=1)|

Here is the culprit! We are performing a full table scan on our art table, which has a stunningly high cost of 30000. The reason for this is likely that there is no computed index on the absolute values of location longitude and the location latitude. Therefore SQL falls back on a full table scan and inspecting over a quarter million rows for every request!

To rectify this issue, we will first add an explicit index on our latitude and longitude columns
```typescript
export class Location {
  @Index()
  @Column('decimal', { precision: 16, scale: 8 })
  lat: number

  @Index()
  @Column('decimal', { precision: 16, scale: 8 })
  lng: number
}
```

Unfortunately even with the indices, we are performing the same full table scan with the above query. We can address this by instead of computing the absolute value on the fly finding
```sql
WHERE art.locationLat > ? - 0.02 AND art.locationLat < ? + 0.02 AND -- same for lng
```
We therefore rewrite our code as
```typescript
const result = await getManager()
        .createQueryBuilder(Art, 'art')
        .where(
          'art.location.lat > :latLB AND art.location.lat < :latUB AND art.location.lng > :lngLB AND art.location.lng < :lngUB',
          {
            latLB: loc.lat - 0.02,
            latUB: loc.lat + 0.02,
            lngLB: loc.lng - 0.02,
            lngUB: loc.lng + 0.02,
          }
        )
        .getMany()
```
The new code has generated the query
```sql
SELECT `art`.`id` AS `art_id`, 
  `art`.`name` AS `art_name`, 
  `art`.`createdAt` AS `art_createdAt`, 
  `art`.`uri` AS `art_uri`, 
  `art`.`type` AS `art_type`, 
  `art`.`numReports` AS `art_numReports`, 
  `art`.`creatorId` AS `art_creatorId`, 
  `art`.`locationLat` AS `art_locationLat`, 
  `art`.`locationLng` AS `art_locationLng` 
FROM `art` `art` 
WHERE `art`.`locationLat` > ? AND `art`.`locationLat` < ? AND `art`.`locationLng` > ? AND `art`.`locationLng` < ?
```
Running an `EXPLAIN ANALYZE` query with our same sample data gives us
| -> Filter: ((art.locationLng > -118.52300000) and (art.locationLng < -118.48300000))  (cost=3414.86 rows=201) (actual time=3.837..204.953 rows=161 loops=1)
    -> Index range scan on art using IDX_b89be0b9a5ac0699ef6d841781, with index condition: ((art.locationLat > 33.99560000) and (art.locationLat < 34.03560000))  (cost=3414.86 rows=7588) (actual time=1.326..124.829 rows=7588 loops=1)
 |
So here we see our index is being used, and the cost is almost 1/10th the full table scan, at only 3414. Only an estimated 7588 rows must be inspected rather than the full near 300,000 before. Running our same load test from before, we have

<p align="center">
<img src="./assets/OptimizeSQL/index-trace.png" width="50%"/>
</p>

[honeycomb](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/7GW7XNXopwc)

While there were a few spikes, most of our requests were below 5 seconds, a big improvement!
loadtest: [nearbyGQLQuery.js](https://github.com/scalableinternetservices/wanderlust/tree/server/src/loadtest/getArt.js)