Honeycomb Dataset: https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/ffkDKSA4RPH
Test: [fetchMap.js]

Although the requirement to have a background process that regularly performs computation was removed from the requirements, we still wanted to observe the performance implications behind adding one to our project. The following function was used as our representative background process, which repeated a cryptographic hashing algorithm on a long string for a user-specified number of times (set to 10 below):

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

An instancen of this background process is set up every time a user requests for the '/app/map' page, like so:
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

In order to gauge how running this background process affected the latency of requests, a separate fetchMap load test was run for when `runBackgroundProcess()` ran its hashing algorithm 5 and 10 times. As a control variable, we also ran the load test when the server did not set up this background process. As seen in Honeycomb.io, the duration of each round-trip request (in ms) progressively increased as the computation requirements of the background process increased: