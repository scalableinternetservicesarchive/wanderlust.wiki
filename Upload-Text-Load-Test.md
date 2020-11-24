One of the most important parts of our application is allowing users to upload artwork they create. In order to test this functionality, we built a loadtest to simulate a user getting a page, waiting a few seconds, then perform a GraphQL mutation to upload a short string of text. The loadtest is found in [textUpload.js](https://github.com/scalableinternetservices/wanderlust/tree/up-load-test/server/src/loadtest/textUpload.js)

Initially, the results were not good at all. In addition to huge amounts of latency, as seen in honeycomb.io
*insert image here*
many of the requests were giving errors, stating that "Column 'creatorId' cannot be null", which was not captured on honeycomb.io, due to GraphQL returning a 200 status code and encoding the error in the body, which was not tracked. Upon investigation, much of this latency appears due to the database queries which were executed for each request. Looking at a trace of one of the inputs, we see no less than 38 database queries being made (!!!)

*insert image here*