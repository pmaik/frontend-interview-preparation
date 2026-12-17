# Promise Methods

## Overview
Promise combinators aggregate or normalize asynchronous results.

## How Does It Work? — Example
```js
const a = Promise.resolve(1);
const b = Promise.reject("error");
Promise.allSettled([a,b]).then(console.log);
```

## 1. Promise.all: Required Independent Results
```js
const [user, permissions] = await Promise.all([getUser(), getPermissions()]);
```
Both operations start before awaiting the aggregate. If one rejects, the aggregate rejects immediately, but the other operation continues unless explicitly canceled.

## 2. Promise.allSettled: Partial Success
```js
const results = await Promise.allSettled([loadChart(), loadAlerts()]);
for (const result of results) {
  if (result.status === 'fulfilled') console.log(result.value);
  else console.error(result.reason);
}
```
Useful for independent dashboard widgets where one failure should not hide successful results.

## 3. Promise.race: First Settlement
```js
const delay = ms => new Promise(resolve => setTimeout(resolve, ms));
Promise.race([delay(100).then(() => 'slow'), Promise.resolve('fast')])
  .then(console.log); // fast
```
A race can implement a waiting deadline, but it does not cancel the losing request. Use AbortController for actual fetch cancellation.

## 4. Promise.any: First Success
```js
Promise.any([Promise.reject('offline'), Promise.resolve('backup')])
  .then(console.log); // backup
```
Useful when equivalent independent sources can provide a valid result. If every input rejects, AggregateError contains the reasons in input order.

## 5. Output Question: Order vs Completion
```js
const slow = new Promise(resolve => setTimeout(() => resolve('A'), 100));
const fast = Promise.resolve('B');
Promise.all([slow, fast]).then(console.log); // ['A', 'B']
```
The result follows input order, even though B finishes first.

## Additional Interview Questions
**Can Promise.all accept numbers?** Yes, ordinary values are normalized into fulfilled promises.

**Does Promise.all start requests?** No. Calling the request functions starts them; the combinator observes their results.

**Which method should I use for optional widgets?** allSettled when every outcome matters independently.


## Important Points to Remember
all: all fulfill, first rejection fails. allSettled: returns all outcomes (iteration/setup errors can reject). race: first settlement wins. any: first fulfillment wins; all reject gives AggregateError. all and allSettled preserve input order. resolve adopts thenables; reject creates a rejected promise. withResolvers exposes promise, resolve and reject in modern runtimes. Empty all/allSettled fulfill with []; empty any rejects; empty race stays pending.

## Common Follow-up Questions
Do combinators cancel remaining operations? No. race vs any? First settlement vs first success.
