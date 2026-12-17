# Event Loop

## Overview

The event loop allows Node.js to execute asynchronous callbacks when their work becomes ready, without blocking JavaScript while waiting for I/O.

## Main phases

| Phase | Purpose |
|---|---|
| Timers | Eligible setTimeout/setInterval callbacks |
| Pending callbacks | Certain deferred I/O callbacks |
| Poll | Receive I/O events and execute callbacks |
| Check | setImmediate callbacks |
| Close callbacks | Certain socket close callbacks |

Internal idle/prepare phases also exist. Modern Node (libuv 1.45+) changed timer processing relative to poll; do not memorize a universal ordering of timers and immediates.

## Microtasks and nextTick

```js
// CommonJS file
console.log('start');
setTimeout(() => console.log('timer'), 0);
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('end');
```

Output in this CommonJS example: start, end, nextTick, promise, timer. ES module top-level execution can produce different ordering. nextTick is not an event-loop phase. Excessive nextTick or microtask scheduling can starve I/O.

```js
const fs = require('node:fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timer'), 0);
  setImmediate(() => console.log('immediate'));
});
```

Inside this I/O callback, immediate normally runs before the timer. At top level, their order is not guaranteed.

## Interview questions

**Does setTimeout(fn, 0) execute immediately?** No, it schedules a callback after a minimum delay and when the loop can run it.

**Does async/await make CPU work non-blocking?** No. A synchronous calculation still blocks the JavaScript thread.

**Browser vs Node event loop?** Both schedule asynchronous work and microtasks, but Node has libuv phases and process.nextTick; browsers also coordinate rendering.
