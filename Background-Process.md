Honeycomb Dataset: https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/ffkDKSA4RPH
Test: [fetchMap.js]

## Overview

Although the requirement to have a background process that regularly performs computation was removed as a requirements, we still wanted to observe the performance implications behind adding one to our project. The following function was used as our representative background process, which repeated a cryptographic hashing computation on a long string for a user-specified number of times (set to 10 below):

``` typescript
function runBackgroundProcess() {
  setInterval(() => {
    for (let i = 0; i < 10; i++) {
      const data =
        'ABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZABCDEFGHIJKLMNOPQRSTUVWXYZ'
      require('crypto').createHash('sha256').update(data).digest('base64')
    }
  }, 100)
}
```

An instance of this background process is set up every time a user requests for the '/app/map' page, like so:
``` typescript
server.express.get('/app/*', (req, res) => {
  const authToken = req.cookies.authToken || req.header('x-authtoken')
  if (req.url == '/app/welcome' || req.url == '/app/login' || req.url == '/app/signup' || authToken) {
    console.log('GET /app')

    // Uncomment this line to test performance with background process
    runBackgroundProcess()

    renderApp(req, res, server.executableSchema)
  } else {
    res.status(403).send('Forbidden')
  }
})
```

In order to gauge how running this background process affected the latency of requests, a [fetchMap](fetchmap.js) load test was run both when the background process performed the hashing computation 5 times and 10 times. As a control variable, we also ran the load test when the server did not set up this background process. As seen in Honeycomb.io, the duration of each round-trip request (in ms) progressively increased as the computation requirements of the background process increased:

![Screen Shot 2020-12-06 at 1.25.37 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 1.25.37 PM.png)

![Screen Shot 2020-12-06 at 1.25.42 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 1.25.42 PM.png)

*Left to right: load tests with no background process, background process w/ 5 repeated computations, background process w/ 10 repeated computations*

### No Background Process

![Screen Shot 2020-12-06 at 1.26.03 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 1.26.03 PM.png)Above: a zoomed in view of the load test run w/ no background process*

As the graphs for no background process demonstrate, the majority of requests are fulfilled in near-zero time. A trace of the longest request among the requests in the 95th percentile (shown below) demonstrates that 634.0 ms is needed for a request in the worst case when a background process is not present.

![Screen Shot 2020-12-06 at 2.19.55 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 2.19.55 PM.png)

### Background Process - 5 Computations

![Screen Shot 2020-12-06 at 1.26.16 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 1.26.16 PM.png)*Above: a zoomed in view of the load test run with a background process running 5 repeated hashing computations*

Once the background process is added and runs the cryptographic hashing algorithm 5 times, the performance begins to worsen. At each instance of time, the duration of each request is approximately double its old value. The following is a trace of the longest request taken:

![Screen Shot 2020-12-06 at 2.20.14 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 2.20.14 PM.png)

### Background Process - 10 Computations

![Screen Shot 2020-12-06 at 1.26.48 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 1.26.48 PM.png)*Above: a zoomed in view of the load test run with a background process running 10 repeated hashing computations*

When the number of repeated hashing computation increases to 10, the duration of each request once again increases, reaching a maximum value of 2,224 ms, the stack trace of which is shown below:

![Screen Shot 2020-12-06 at 2.20.26 PM](/Users/owner/Desktop/Screen Shot 2020-12-06 at 2.20.26 PM.png)

### Conclusion

Every 100 ms, `setInterval()` will add the repeating cryptographic hashing function to the Node.js event queue. Because Node.js is a single-threaded environment, the computations *must* be run to completion before the rest of the server logic at 'app/map' can run, and there is no chance to parallelize through the usage of multi-threading. As the number of computational overhead increases within the background process, each request is shown to take an increased amount of time before it completes, ultimately leading to a slower user experience. One way to avoid this performance degradation would be to repeat this computation as sparsely as possible, i.e. by increasing the time interval on `setInterval()`. If a background process does not need to be repeated so frequently, it is best to limit the number of times it is run to avoid degrading performance too much. Another solution if the background process is particularly computation-heavy is to run it asynchronously in a separate process, outside the application server in a different machine. This way, hardware resources such as CPU and RAM do not need to be shared, and the single thread of Node.js can dedicate itself to the pure application logic while the background process can regularly run elsewhere.