# Web Workers

## Overview
Web Workers execute JavaScript in a separate worker context, allowing CPU-heavy tasks to run without blocking the browser main thread. Workers communicate using messages and cannot directly access the DOM.

## Example
```js
// main.js
const worker = new Worker(new URL('./worker.js', import.meta.url), { type: 'module' });
worker.onmessage = e => console.log(e.data);
worker.postMessage([1, 2, 3]);
// worker.terminate() when finished
```
```js
// worker.js
self.onmessage = e => {
  self.postMessage(e.data.reduce((sum, n) => sum + n, 0));
};
```
## Data transfer
Messages use structured cloning. Transferable objects such as ArrayBuffer can transfer ownership without copying; the sender's buffer becomes detached. SharedArrayBuffer allows shared memory under required security conditions and may need Atomics.

## Practical use cases
Large CSV parsing, image processing, expensive calculations and search indexing. Small tasks may not benefit because worker startup and messaging have overhead.

## React integration
Create workers in an effect or a managed service, register message/error handlers, and terminate dedicated workers during cleanup. Track request IDs when multiple jobs are outstanding.

## Follow-up Questions
**Worker vs async/await?** Await suspends a function; a worker can execute CPU work on another thread.

**Can workers use fetch?** Yes, many browser APIs are available, but not the DOM.

**Dedicated vs shared worker?** Dedicated workers serve their creator; shared workers can serve multiple eligible contexts.
