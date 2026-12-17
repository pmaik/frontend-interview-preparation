# Callbacks and Callback Hell

## Overview
A callback is a function passed to another function for invocation. Callback hell occurs when dependent callbacks become deeply nested, making control flow and error handling difficult.

## How Does It Work? — Example
```js
getUser(id, (err, user) => {
  if (err) return handleError(err);
  getOrders(user.id, (err, orders) => {
    if (err) return handleError(err);
    showOrders(orders);
  });
});
// With Promise-based APIs:
async function load(id) {
  try {
    const user = await getUserAsync(id);
    showOrders(await getOrdersAsync(user.id));
  } catch (err) { handleError(err); }
}
```

## Converting a Callback API to a Promise
```js
function readUser(id) {
  return new Promise((resolve, reject) => {
    getUser(id, (error, user) => {
      if (error) return reject(error);
      resolve(user);
    });
  });
}
```
This adapter lets callers use then or await. Do not wrap APIs that already return promises unnecessarily.

## Why Callback Hell Is Difficult
Nested callbacks mix business logic, sequencing and error handling. Each operation may require its own error branch. Named functions can reduce nesting even without promises. Promises make dependent operations easier to compose.

## Practical Use Case
Callbacks remain appropriate for button clicks, subscriptions and repeated events. A promise represents one eventual outcome, so it is not a direct replacement for a stream of events.

**Can a callback run more than once?** Yes, depending on the API. A promise settles only once.


## Important Points to Remember
Callbacks can be synchronous (map) or asynchronous (timers). Named functions, promises and async/await can reduce nesting. Node-style callbacks commonly receive error first.

## Common Follow-up Questions
Are callbacks obsolete? No, they are useful for events and array methods.
