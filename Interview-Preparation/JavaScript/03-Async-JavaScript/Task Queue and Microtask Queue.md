# Task Queue and Microtask Queue

## Overview
Tasks include timer callbacks and input events. Microtasks include Promise reactions, queueMicrotask and MutationObserver notifications.

## How Does It Work? — Example
```js
setTimeout(() => console.log("T"), 0);
Promise.resolve().then(() => {
  console.log("M1");
  queueMicrotask(() => console.log("M2"));
});
// M1, M2, T
```

## 1. Scheduling Rules
A task may schedule multiple microtasks. At a microtask checkpoint, the browser runs queued microtasks until the queue is empty, including newly added microtasks. It then continues with the event loop. A microtask does not interrupt a running function.

## 2. Output-based Question
```js
Promise.resolve().then(() => {
  console.log('A');
  Promise.resolve().then(() => console.log('C'));
});
Promise.resolve().then(() => console.log('B'));
setTimeout(() => console.log('D'), 0);
// A, B, C, D
```
Initially A and B are queued. A appends C behind B. The queue drains before D runs.

## 3. Promise Chains and Queue Order
```js
Promise.resolve().then(() => console.log(1))
  .then(() => console.log(2));
queueMicrotask(() => console.log(3));
// 1, 3, 2
```
The second then is not ready until the first handler finishes. It is queued behind 3.

## 4. queueMicrotask vs Promise.then
Both schedule microtasks, but a thrown error inside queueMicrotask is reported as an uncaught exception, while a thrown error in then rejects the returned promise. queueMicrotask does not create a promise for its result.

## Practical Use Case
Libraries use microtasks to batch small updates after synchronous work. Avoid using recursive microtasks to split CPU-heavy work because they can starve input and painting.

## Additional Interview Questions
**Is there one global task queue?** No. Browsers maintain task queues and choose runnable tasks according to their scheduling rules.

**Is every asynchronous callback a microtask?** No. Timer and many event callbacks run in tasks; promise reactions run in microtasks.


## Important Points to Remember
The browser can have multiple task queues. Microtasks are drained in enqueue order at checkpoints. requestAnimationFrame runs in rendering steps, not the ordinary timer queue.

## Common Follow-up Questions
Is a Promise executor a microtask? No, it runs synchronously. Code after await normally resumes as a microtask.
