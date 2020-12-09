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
To test the effect of the number of DB connections on our application performance, we ran the loadTest [getArt.js](https://github.com/scalableinternetservices/wanderlust/blob/62b6f5b6a30840f3fc89dd74b5033f457026d780/server/src/loadtest/getArt.js) with the number of database connections set to 5 (baseline), 14, 28, 56, and 112. The results of the load tests can be seen below:

<img width=1000 src='./assets/DbConnections/all-heatmap-and-p95.png'>

*Left to right: Load tests with number of DB connections set to 5, 14, 48, 56, and 112*

We can see that from the baseline of 5 database connections, increasing the number of database connections decreases the duration of our requests. If we look more closely at the longest request from each of the first four load tests, we can see the performance improvement as well.

However, we noticed that the overall performance seems to have worsened during our last load test, with a maximum of 112 database connections. This is due to the overhead cost associated with opening these connections. Similarly to the law of diminishing returns in economics, eventually we will reach a point where allowing more database connections no longer guarantees better performance. Therefore, we have to be cautious about creating too many database connections. 

From the p95 graphs and heatmaps above, we can see that the improvement becomes minimal as we double the amount of database connections from 24 to 56, and doubling the number of database connections further to 112 actually increases the duration of our requests. Thus, tweaking the maximum number of database connections and determining the "sweet spot" for our application was the purpose of this experiment. Now, we'll look at the traces of the longest request from each of the load tests.

### 5 Database Connections (Baseline)

<img width=1000 src='./assets/DbConnections/longest-5.png'>

With the number of database connections set to 5, the longest request took a total of 19.44 seconds. We can see that a great deal of time is spent idle, before making the query. This is likely the time that the server must wait for an open database connection before it can process its query.

### 14 Database Connections

<img width=1000 src='./assets/DbConnections/longest-14.png'>

With 14 database connections, the longest request took 9.67 seconds, a dramatic improvement from the baseline. We can see that with more open database connections, the server spends less time waiting before executing the query.

### 28 Database Connections

<img width=1000 src='./assets/DbConnections/longest-28.png'>

With 28 database connections, the longest request took 9.79 seconds. Although there was a small increase in duration compared to the previous load test, it appears this spike could be attributed to the amount of time to Get Session query took. Regardless, we can still see that the amount of time between when Get Session returned, and when the query was executed, decreased due to the increased number of database connections.

### 56 Database Connections

<img width=1000 src='./assets/DbConnections/longest-56.png'>

With 56 database connections, the longest request took 8.12 seconds. Similar to the previous examples, if we look at the amount of time before the server is able to make the query to fetch the art, we can see that that amount of time has decreased with the greater number of database connections. This is what we set the maximum connection limit of our application to.

### 112 Database Connections (Additional test)

<img width=1000 src='./assets/DbConnections/longest-112.png'>

The image above shows the longest request of the load test with 112 database connections took 9.62 seconds. This is actually an increase in duration compared to the load test with 56 database connections. This is in line with what was discussed earlier regarding the similarity to the law of diminishing returns (from economics) that we experienced with this optimization experiment. 

## Additional Information:
Honeycomb Dataset: https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/cSkvRb2Pimi


Load Test: [getArt.js](https://github.com/scalableinternetservices/wanderlust/blob/62b6f5b6a30840f3fc89dd74b5033f457026d780/server/src/loadtest/getArt.js)

