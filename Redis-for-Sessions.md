# Redis Optimization for Sessions
During our optimization, we realized that every graphql query to wanderlust would make a database query to the `Session` table. We expect a user to make multiple graphql queries during one sitting with the app, so this database query would be repeated for the same information. One solution we try below is using Redis to cache these queries in memory which can speed up requests to `/graphql`.
## Baseline
Before this optimization, we saw a P95 request duration of around 1.6 seconds when using the [getArt.js](https://github.com/scalableinternetservices/wanderlust/blob/62b6f5b6a30840f3fc89dd74b5033f457026d780/server/src/loadtest/getArt.js) load test. If we create a span around were the session is queried, we see that that takes up a majority of request duration.

<img width="999" alt="Screen Shot 2020-12-06 at 2 33 49 AM" src="https://user-images.githubusercontent.com/33593205/101277898-80b0d400-376c-11eb-89e8-e695af952cde.png">

It is clear here that increasing the efficiency of this process can greatly improve our request time.

## Hypothesis
 What we aim for here is a time for space trade-off. In duplicating the data from the database into faster memory, we anticipate that we can reduce the duration of requests to `/graphql`. This is because Redis operates in memory rather than on disk which is slower than main memory.

## Experimentation and Improvement
The changes required to add Redis were rather minimal since the project already had a Redis instance. Aside from importing the ioredis package, we simply had to choose what data we wanted to store and when we wanted to access it. Also take note of the Get Session span around this block.

```diff
   asyncRoute(async (req, res, next) => {
     const authToken = req.cookies.authToken || req.header('x-authtoken')
     if (authToken) {
-      const session = await Session.findOne({ where: { authToken }, relations: ['user'] })
       let span = beeline.startSpan({
         name: 'Get Session',
       })
+      const cachedSession = await redis.get(authToken)
+      let session
+      if (cachedSession) {
+        session = JSON.parse(cachedSession) as Session
+      } else {
+        session = session || await Session.findOne({ where: { authToken }, relations: ['user'] })
+        await redis.set(authToken, JSON.stringify(session), 'EX', 15)
+      }
       if (session) {
         const reqAny = req as any
         reqAny.user = session.user
       }
       beeline.finishSpan(span)
     }
     next()
   })
```

After making this change, we can rerun our load test and see a difference in query time. We see that the P95 duration is reduced from a peak of 1.6 seconds to a peak of 1 second.

<img width="500" alt="Screen Shot 2020-12-06 at 2 33 16 AM" src="https://user-images.githubusercontent.com/33593205/101277900-827a9780-376c-11eb-881b-1558b03f6648.png">

In addition, we can see that the amount of time it duration of the Get Session span has also been reduced and the two queries there have disappeared.
### Before Redis
<img width="999" alt="Screen Shot 2020-12-06 at 2 33 49 AM" src="https://user-images.githubusercontent.com/33593205/101277898-80b0d400-376c-11eb-89e8-e695af952cde.png">

### After Redis
<img width="1008" alt="Screen Shot 2020-12-06 at 2 43 57 AM" src="https://user-images.githubusercontent.com/33593205/101278012-3714b900-376d-11eb-931b-f3e99197e0ba.png">

However, if we observer the requests at the spikes, we see that the Get Session span still has database queries and is long. This is likely to do with the fact that the Redis entries expire after a short period of time.

<img width="1001" alt="Screen Shot 2020-12-06 at 2 33 30 AM" src="https://user-images.githubusercontent.com/33593205/101277899-81e20100-376c-11eb-99e0-13d383c898c6.png">

We can confirm this by increasing the amount of time that the Session entries live in Redis. Below, we see that we don't have spikes to the extent that we had before. We end up getting more than a 50% improvement.

<img src="assets/RedisForSessions/FinalLittleGraph.png">

## Extra
[Honeycomb Data](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/poJr6fT9NKo)

[Final Optimized Honeycomb](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/DEFMCkYN5Ld)