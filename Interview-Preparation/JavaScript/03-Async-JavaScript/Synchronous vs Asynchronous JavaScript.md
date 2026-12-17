# Synchronous vs Asynchronous JavaScript

## Overview
Synchronous code executes on the current call stack. Asynchronous operations allow waiting for I/O or timers without blocking the main thread.

## How Does It Work? — Example
```js
console.log("A");
setTimeout(() => console.log("B"), 0);
console.log("C"); // A, C, B
```

## How Does It Work?
The call stack executes synchronous functions in last-in, first-out order. When a browser starts a network request, the browser manages the waiting outside the current JavaScript execution. When a result becomes available, the runtime schedules the relevant continuation.

```js
function work() { console.log('Work'); }
console.log('Start');
work();
fetch('/api/users').then(() => console.log('Response'));
console.log('End');
// Start, Work, End, Response (if fetch succeeds)
```

| Synchronous | Asynchronous |
|---|---|
| Caller waits for function to return | Result may become available later |
| Long computations block the main thread | Waiting for I/O need not block the main thread |
| Direct return and throw | Often promises and rejection handlers |

## Practical Use Case
A dashboard can show a loading indicator while waiting for data. However, processing a huge response synchronously can still freeze the interface. Split expensive work or move suitable computations to a Web Worker.


## Important Points to Remember
Browser APIs handle waiting; callbacks run later. Async does not necessarily mean parallel. CPU-heavy synchronous work blocks rendering.

## Common Follow-up Questions
Does await block the thread? No, it suspends the async function. Use Web Workers for CPU-heavy work.
