## Overview
One of the potential optimizations we explored in class was tweaking the number of database connections. As we try to scale our application, we notice that the number of queries that our application can process at once is limited by the number of connections our app server has with our database, MySQL. We learned in class that one database connection can process at most one query, and adjusting the number of database connections is one way we can optimize our application performance. 

Originally, our application is set to have 5 database connections, denoted by the `connectionLimit` field in our `initORM()` function:
``` typescript
export async function initORM() {
  return await createConnection({
    ...baseConfig,
    type: 'mysql',
    username: process.env.MYSQL_USER || 'root',
    synchronize: true,
    logging: false,
    entities: [User, Session, Art, Location],
    legacySpatialSupport: false,
    extra: {
      connectionLimit: 5,
    },
  })
}
```

Before load testing, we update the maximum number of connections on the SQL server to make sure that it can accomodate the increased number of connections. To do so, we logged into the SQL server and ran the following commands:

``` SQL
-- Show current number of max connections
SHOW VARIABLES LIKE 'max_connections';

-- Increase number of max connections to 1024
SET GLOBAL max_connections = 1024;
```

## Testing
To test the effect of the number of DB connections on our application performance, we ran the loadTest [getArt.js](https://github.com/scalableinternetservices/wanderlust/blob/62b6f5b6a30840f3fc89dd74b5033f457026d780/server/src/loadtest/getArt.js) with the number of database connections set to 5 (baseline), 14, 28, and 56. The results of the load tests can be seen below:

<img width=1000 src='./assets/DbConnections/all-heatmap-and-p95.png'>

*Left to right: Load tests with number of DB connections set to 5, 14, 48, and 56*

We can see that from the baseline of 5 database connections, increasing the number of database connections decreases the duration of our requests. If we look more closely at the longest request from each of the four load tests, we can see the performance improvement as well.

### 5 Database Connections (Baseline)

<img width=1000 src='./assets/DbConnections/longest-5.png'>

With the number of database connections set to 5, the longest request took a total of 13.21 seconds. We can see that a great deal of time is spent idle, before making either query (to fetch the session or fetch the artwork). This is likely the time that the server must wait for an open database connection to process its query.

### 14 Database Connections

<img width=1000 src='./assets/DbConnections/longest-14.png'>

With 14 database connections, the longest request took 10.58 seconds, a sizeable improvement from the baseline. This is due to the drastic reeduction in the amount of time spent waiting for an open database connection before either query.

### 28 Database Connections

<img width=1000 src='./assets/DbConnections/longest-28.png'>

With 28 database connections, the longest request took 8.66 seconds. If we pay attention to the amount of time the server spends waiting to make a query, we can see that that amount of time is also generally much lower than in the previous load test conditions.

### 56 Database Connections

<img width=1000 src='./assets/DbConnections/longest-56.png'>

Finally, with 56 database connections, the longest request took 7.77 seconds. Similar to the previous examples, if we look at the amount of time before the server is able to make either query - for the session or for the art - we can see that that amount of time has decreased with the greater number of database connections. This is what we set our maximum connection limit to.

### 112 Database Connections (Additional test)

<img width=1000 src='./assets/DbConnections/longest-112.png'>

Although the load test run with 112 database connections is not shown in the first figure with the heatmaps, the image above shows the longest request of that load test, which took 9.62 seconds. This is actually an increase in duration compared to the load test with 56 database connections.

In fact, a greater number of database connections does not necessarily guarantee better performance. There is still an overhead cost associated with opening these connections, and therefore we have to be cautious about creating too many database connections. Already, with the four examples above, we can see that the improvement becomes minimal as we double the amount of database connections from 24 to 56, and doubling the number of database connections further to 112 actually increases the duration of our requests. Thus, tweaking the maximum number of database connections and determining the "sweet spot" for our application was the purpose of this experiment.

## Additional Information:
Honeycomb Dataset: https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/wjy2jzN7uAQ

Honeycomb Dataset for additional test: https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/ETwtfBS3kVE

Load Test: [getArt.js](https://github.com/scalableinternetservices/wanderlust/blob/62b6f5b6a30840f3fc89dd74b5033f457026d780/server/src/loadtest/getArt.js)

