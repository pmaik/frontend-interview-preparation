# Promise Chaining

## Overview
Every then call returns a new promise, allowing dependent operations to be composed.

## How Does It Work? — Example
```js
fetch("/api/users/1")
  .then(r => {
    if (!r.ok) throw new Error("HTTP error");
    return r.json();
  })
  .then(user => fetch(`/api/orders/${user.id}`))
  .then(r => {
    if (!r.ok) throw new Error("HTTP error");
    return r.json();
  })
  .then(console.log).catch(console.error);
```

## 1. Transformation and Adoption
```js
Promise.resolve(2)
  .then(n => n * 3)
  .then(n => Promise.resolve(n + 1))
  .then(console.log); // 7
```
Each handler receives the previous fulfillment value. If it returns a promise, the next stage waits for that promise.

## 2. Missing Return
```js
Promise.resolve(1)
  .then(n => { n * 2; })
  .then(console.log); // undefined
```
A block-bodied arrow function needs an explicit return.

## 3. Branching vs Chaining
```js
const p = Promise.resolve(2);
p.then(n => n + 1).then(console.log); // 3
p.then(n => n * 10).then(console.log); // 20
```
Both branches start with 2, not with each other's result.

## 4. Sequential Processing with reduce
```js
const steps = [n => n + 1, n => Promise.resolve(n * 2)];
const result = steps.reduce((p, step) => p.then(step), Promise.resolve(3));
result.then(console.log); // 8
```
This pattern is useful when the number of dependent operations is dynamic.

## 5. Error Recovery
```js
Promise.reject('failed')
  .catch(() => 10)
  .then(n => n + 1)
  .then(console.log); // 11
```
Returning a fallback from catch turns the chain into a fulfilled promise. Throw again if callers should see the failure.

## Additional Interview Questions
**What happens if a handler is omitted?** Fulfillment values or rejection reasons pass through to the next promise.

**Does chaining automatically cancel work on error?** No. It skips subsequent fulfillment handlers but does not cancel already started operations.


## Important Points to Remember
Returning a value fulfills the next promise; returning a promise adopts its outcome; throwing rejects it. Missing return means the next promise fulfills with undefined and does not wait for detached work.

## Common Follow-up Questions
Does then mutate the original promise? No. Multiple then calls on one promise create independent chains.
