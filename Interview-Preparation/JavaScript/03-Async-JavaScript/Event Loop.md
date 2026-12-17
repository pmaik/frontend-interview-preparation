# Event Loop

## Overview
The event loop coordinates JavaScript execution, scheduled callbacks and browser rendering.

## How Does It Work? — Example
```js
console.log("Start");
setTimeout(() => console.log("Timer"), 0);
Promise.resolve().then(() => console.log("Promise"));
queueMicrotask(() => console.log("Microtask"));
console.log("End");
// Start, End, Promise, Microtask, Timer
```

## 1. Main Components
| Component | Responsibility |
|---|---|
| Call stack | Tracks currently executing functions |
| Browser APIs | Manage timers, networking and events |
| Task queues | Hold runnable tasks from different sources |
| Microtask queue | Holds promise reactions and other microtasks |
| Event loop | Coordinates tasks, microtasks and rendering |

## 2. Step-by-step Output Question
```js
console.log('1');
setTimeout(() => console.log('2'), 0);
new Promise(resolve => {
  console.log('3');
  resolve();
}).then(() => {
  console.log('4');
  queueMicrotask(() => console.log('5'));
});
console.log('6');
// 1, 3, 6, 4, 5, 2
```
1. The script prints 1 and registers a timer.
2. The Promise executor immediately prints 3.
3. The then reaction is queued as a microtask.
4. The script prints 6 and finishes.
5. The microtask prints 4 and queues another microtask, which prints 5.
6. The timer task eventually prints 2.

## 3. Nested Scheduling
```js
setTimeout(() => {
  console.log('A');
  Promise.resolve().then(() => console.log('B'));
}, 0);
setTimeout(() => console.log('C'), 0);
// A, B, C
```
The microtask checkpoint after the first timer drains B before the second timer executes.

## 4. Rendering and Responsiveness
The browser may update styles, layout and paint at rendering opportunities. Long tasks and endless microtasks can delay these updates. A Promise continuation is not a way to yield to rendering because microtasks are drained before the next rendering opportunity.

```js
// Bad: can starve rendering indefinitely
function repeat() { queueMicrotask(repeat); }
// repeat(); // Do not run
```
For large computations, consider workers or chunking work into separate tasks. requestAnimationFrame is useful for visual updates, not for expensive computations.

## 5. Browser vs Node.js
Node.js has phases such as timers, poll and check, and APIs such as setImmediate and process.nextTick. Do not assume browser ordering rules determine every Node.js output question. In particular, nextTick has special scheduling behavior and module context can affect ordering.

## Additional Interview Questions
**Does setTimeout(fn, 0) execute immediately?** No. It makes a callback eligible later; the current work and microtasks must finish first.

**Why does a long loop freeze the UI?** It occupies the main thread, preventing input handling and rendering.

**Does the event loop execute callbacks itself?** It coordinates scheduling; JavaScript callbacks execute on the relevant JavaScript thread.


## Important Points to Remember
A task runs to completion; then pending microtasks are drained, including newly queued microtasks. The browser may render before selecting another task. Rendering is not guaranteed after every task. Node.js has additional phases and nextTick behavior.

## Common Follow-up Questions
Why does Promise.then run before a zero-delay timer? Promise reactions are microtasks. Can microtasks starve rendering? Yes.
