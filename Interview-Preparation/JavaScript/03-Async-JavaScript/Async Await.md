# Async Await

## Overview
Async/await is syntax built on Promises. An async function always returns a promise; await suspends that function until the awaited value is resolved.

## How Does It Work? — Example
```js
async function run() {
  console.log("A");
  await 0;
  console.log("B");
}
run();
console.log("C"); // A, C, B

async function load() {
  try { return await getUser(1); }
  catch (err) { console.error(err); return null; }
}
```

## 1. Relationship with Promises
```js
async function getValue() { return 10; }
getValue().then(console.log); // 10
async function fail() { throw new Error('Oops'); }
fail().catch(console.error);
```
Returning a value fulfills the async function's promise; throwing rejects it.

## 2. Output Question
```js
async function run() {
  console.log(1);
  await Promise.resolve();
  console.log(2);
}
console.log(3);
run();
Promise.resolve().then(() => console.log(4));
console.log(5);
// 3, 1, 5, 2, 4
```
The await continuation is queued before the explicit then reaction in this example.

## 3. return vs return await
```js
async function load() {
  try {
    return await getUser(1);
  } catch (error) {
    return null;
  }
}
```
Await is useful here because it lets the local catch handle a later rejection. Returning the promise directly would let that rejection propagate to the caller instead.

## 4. Avoid Accidental Sequential Requests
```js
const [users, products] = await Promise.all([getUsers(), getProducts()]);
```
Use this when the requests are independent. If products depend on users, await users first.

## 5. React Effect and Cancellation
```jsx
useEffect(() => {
  const controller = new AbortController();
  async function load() {
    try {
      const response = await fetch(`/api/users/${id}`, { signal: controller.signal });
      if (!response.ok) throw new Error('Request failed');
      const data = await response.json();
      if (!controller.signal.aborted) setUser(data);
    } catch (error) {
      if (!controller.signal.aborted) setError(error);
    }
  }
  load();
  return () => controller.abort();
}, [id]);
```
Do not make the effect callback itself async: React expects a cleanup function or undefined, not a promise. Cancellation and checking the signal help avoid stale results.

## Additional Interview Questions
**Does await work outside async functions?** At module top level, yes; not in ordinary non-async functions.

**Can async/await replace every callback?** No. Repeated events and subscriptions still need suitable event or stream APIs.


## Important Points to Remember
Code before the first await runs synchronously. Await accepts ordinary values and thenables. Top-level await is supported in ES modules. Returning a promise without awaiting inside try may bypass the local catch for a later rejection.

## Common Follow-up Questions
Does async return the same promise object? No, it returns its own promise adopting the outcome.
