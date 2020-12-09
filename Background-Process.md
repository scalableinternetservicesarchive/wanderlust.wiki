Honeycomb Dataset: https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/qr4kPGdBg1g
Test: [fetchMap.js]

## Overview

Although the requirement to have a background process that regularly performs computation was removed as a requirements, we still wanted to observe the performance implications behind adding one to our project. The following function was used as our representative background process, which repeat a cryptographic hashing computation on a long string for a user-specified number of times (set to 10 below) every 2 seconds:

``` typescript
function runBackgroundProcess() {
  setInterval(() => {
    for (let i = 0; i < 10; i++) {
      const data =
        'ABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZ'
      require('crypto').createHash('sha256').update(data).digest('base64')
    }
  }, 2000)
}
```

An instance of this background process is set up when the app is rendered, like so:
``` typescript
export function renderApp(req: Request, res: Response, schema: any) {
  // run background process
  runBackgroundProcess()

  const apolloClient = new ApolloClient({
    ssrMode: true,
    link: new SchemaLink({ schema }),
    cache: new InMemoryCache(),
  })
  
  // render app
  ...
}
```

In order to gauge how running this background process affected the latency of requests, a [fetchMap](fetchmap.js) load test was run both when the background process performed the hashing computation 10 times and 20 times. As a control variable, we also ran the load test when the server did not set up this background process. As seen in Honeycomb.io, the duration of each round-trip request (in ms) progressively increased as the computation requirements of the background process increased, especially when the number of concurrent users is high:

![All background processes heat map](./assets/BackgroundProcess/BGProcessHeatmap.png)

![All background processes P95](./assets/BackgroundProcess/BGProcessP95.png)

*Left to right: load tests with no background process, background process w/ 10 repeated computations, background process w/ 20 repeated computations*

### No Background Process (Control)

![No background process performance](./assets/BackgroundProcess/NoBGProcess.png)*Above: a zoomed in view of the load test run w/ no background process*

As the graphs for no background process demonstrate, the majority of requests are fulfilled in near-zero time. A trace of the longest request among the requests in the 95th percentile (shown below) demonstrates that 441.4 ms is needed for a request in the worst case when a background process is not present.

![No background process performance](./assets/BackgroundProcess/NoBGProcessTrace.png)

### Background Process - 10 Computations

![10 background processes performance](./assets/BackgroundProcess/10BGProcess.png)*Above: a zoomed in view of the load test run with a background process running 10 repeated hashing computations*

Once the background process is added and runs the cryptographic hashing algorithm 10 times, the performance begins to worsen. At each instance of time, the duration of each request is higher than its old value. Once the number of concurrent users reaches about 300 towards the end of the load test, the overhead of running the background process computation starts to spike, causing heavy overhead every 2 seconds. The following is a trace of the longest request taken:

![5 background processes performance](./assets/BackgroundProcess/10BGProcessTrace.png)

### Background Process - 20 Computations

![20 Background Processes performance](./assets/BackgroundProcess/20BGProcess.png)*Above: a zoomed in view of the load test run with a background process running 20 repeated hashing computations*

When the number of repeated hashing computation increases to 20, the duration of each request once again increases. The duration reaches a maximum value of 3,360 ms, the stack trace of which is shown below:

![20 background performances trace](./assets/BackgroundProcess/20BGProcessTrace.png)

Once again, the performance is at its worst when the number of concurrent users is at its highest, showing high spikes in request duration every 2 seconds at around the same time that the trial with 10 computations spiked. This is when the background process's computations are actively holding user requests from completing.

### Conclusion

Every 2 seconds, `setInterval()` will add the repeating cryptographic hashing function to the Node.js event queue. Because Node.js is a single-threaded environment, the computations *must* be run to completion before anything else can be run, and there is no chance to parallelize across multiple cores through the usage of multi-threading. As the number of computational overhead increases within the background process, each request is shown to take an increased amount of time before it completes, eventually becoming a bottleneck for users, who are forced to wait for the background process to finish before their request can be fulfilled. One way to avoid this performance degradation would be to repeat this computation as sparsely as possible, i.e. by increasing the time interval on `setInterval()`. If a background process does not need to be repeated so frequently, it is best to limit the number of times it is run to avoid degrading performance too much. Another solution if the background process is particularly computation-heavy is to run it asynchronously in a separate process, outside the application server in a different machine. This way, hardware resources such as CPU and RAM do not need to be shared, and the single thread of Node.js can dedicate itself to the pure application logic while the background process can regularly run elsewhere without directly blocking app progress.