One of the most basic features of Wanderlust is simply accessing the map. We test this functionality using [mapScript.js](https://github.com/scalableinternetservices/wanderlust/blob/dd7e7584d4ee7e1912925368f6bd9acc0ad47c5d/server/src/loadtest/mapScript.js).

In class, the professor pointed out that the server made API calls to itself when rendering the page on the server. Because of this, we were suggested to change HttpLink to SchemaLink on the server so the server knows that it can make it's graphql queries directly instead of making an API call.

## Baseline
If we put some load on our application, we can see some clear performance degradation:

<img width=500 src='./assets/SchemaQuery/BeforeGraph.png'>

Upon inspection of one of the longer lasting requests, we find this:

<img width=500 src='./assets/SchemaQuery/IckySpan.png'>

## Hypothesis
We predict that switching the link in the Apollo Client from HttpLink to SchemaLink will significantly reduce the duration of the requests to the map page. This is because we will no longer be waiting on web requests.

## Experimentation and Improvement

The initial data in our baseline is not the most useful data, because it doesn't show what is taking so much time specifically. However, we do find the problem near `renderToString` which we find happens after the long gap.

```ts
getDataFromTree(app)
	.then(() => {
		const apolloState = apolloClient.extract()
		const body = ReactDOMServer.renderToString(app)
		const styles = engine.getCss()
		const html = ReactDOMServer.renderToString(
```

Before our two calls to `renderToString`, we have to wait for the promise returned by `getDataFromTree` to resolve. `getDataFromTree` makes the necessary graphql queries to render the page. We can prove that this is the problem by adding a honeycomb span.

```diff
+	const span = beeline.startSpan({
+		name: 'graphql',
+	})
		getDataFromTree(app)
			.then(() => {
+				beeline.finishSpan(span)
				const apolloState = apolloClient.extract()
				const body = ReactDOMServer.renderToString(app)
```

If we do this, we get the following:

<img width=500 src='./assets/SchemaQuery/BeforeSpans.png'>

Clearly, it is this promise that is taking a long time. So, we need to either reduce the number of queries that `getDataFromTree` makes or reduce the time that those queries take. These queries are made using the client `apolloClient` specified in the `<ApolloProvider/>` tag. Looking at the [definition of apolloClient](https://github.com/scalableinternetservices/wanderlust/blob/dd7e7584d4ee7e1912925368f6bd9acc0ad47c5d/server/src/render.tsx#L14-L33), we see that `apolloClient` creates an `HttpLink`. This sounds bad. Because we are server side rendering, this is all happening from the server. Why are we opening an HTTP connection to ourselves? If only there was some option that...

> "assists with mocking and server-side rendering" – [Apollo Docs](https://www.apollographql.com/docs/link/#available-links)

[SchemaLink](https://github.com/apollographql/apollo-link/tree/master/packages/apollo-link-schema), indeed provides a better alternative. If we use `SchemaLink` instead, we not only end up with [shorter code](https://github.com/scalableinternetservices/wanderlust/blob/beea3d74a33ca7092afdc57fd9bca224e1e1cb22/server/src/render.tsx#L15-L20), but we also get better performance:

<img width=500 src='./assets/SchemaQuery/AfterGraph.png'>

Our span's duration has also been reduced:

<img width=500 src='./assets/SchemaQuery/AfterSpans.png'>

This reduced the total time from 1.2 seconds to around .35 seconds. While this reduction is less than an order of magnitude, it was practically free, as making an HTTP request to oneself is usually not advisable.

## Honeycomb Data
* [Before Optimizing](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/mMqLCcVPKds)

* [After Optimizing](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/nsDoNk8NPHJ)