# Decoupling and Dataloader

In order to fully setup our GraphQL API, we needed to decouple our GraphQL from the Database. This was mainly due to the circular relationships that exist and could be queried, such as getting a piece of art, then the creator, then all pieces of art that user had made. To do this, we modified our ORM to lazily load OneToMany and ManyToMany relationships, and then rewrote custom resolvers for `User` and `Art` to fetch these relations on demand.

While this granted us great flexibility when it comes to querying, we created an N+1 problem on the server side. Running our a small load test which used our main query to get nearby pieces of artwork, we had the unfortunate P(95) of roughly 12 seconds with only 50 VUs being tested

<p align="center">
<img src="./assets/Dataloader/initial-heatmap.png" width="50%"/>
</p>

We can see this result is likely due to the many queries we run to get the author for each additional piece of artwork, seen in the trace below

<p align="center">
<img src="./assets/Dataloader/initial-trace.png" width="50%"/>
</p>

In order to resolve this issue, we turn the Dataloader library. This library performs batched key-value queries, so in a case like the above, where we are making ~30 concurrent queries to the database, each one getting just 1 value, we can replace it with a single query getting a list of IDs. We introduce our dataloader library and create a loader for users, putting
```typescript
async function batchLoadUsers(keys: readonly number[]): Promise<(User | null)[]> {
  const users = await User.find({ where: { id: In([...keys]) } })
  const hashmap = new Map<number, User>()
  users.forEach(u => hashmap.set(u.id, u))
  return keys.map(k => hashmap.get(k) || null)
}
export interface Loaders {
  user: DataLoader<number, User | null>
}
export function Loaders(): Loaders {
  return {
    user: new DataLoader<number, User | null>(keys => batchLoadUsers(keys)),
  }
}
```
This then gets all the users associated with the given keys, then returns the users in order, or null if the value was not found. We then replace our `User.findOne()` request with `UserLoader.load(id)`, then the libary handles the complexity of batching multiple queries together. This isn't supposed to replace a cache, and the lifetime of the `Loaders` is only the life of the request. Running our same load test, we see an average P(95) of only about 2.5 seconds with 50 users, and a peak of only about 6 seconds, twice the speed of the previous version

<p align="center">
<img src="./assets/Dataloader/v1-heatmap.png" width="50%"/>
</p>

[honeycomb](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/h2ZNLMJkQtm)
Attempting to further degrade our performance we can increase the number of users to push the service to the limit. We will attempt with a 30 second ramp up to 250 users, 30 seconds at that level then a 30 second ramp down to 0.

<p align="center">
<img src="./assets/Dataloader/v1-250heatmap.png" width="50%"/>
</p>

[honeycomb](https://ui.honeycomb.io/wanderlust/datasets/wanderlust/result/ruU16tbLNgp)

This gives us a much slower P(95) of around 14 seconds at the peak, an unacceptable level for users. However, this is a huge improvement over the initial performance, allowing us to have 5x the users with the roughtly the same performance.

loadtest: [nearbyGQLQuery.js](https://github.com/scalableinternetservices/wanderlust/tree/server/src/loadtest/getArt.js)