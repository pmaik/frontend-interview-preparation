# Memory Management

## Overview
JavaScript automatically manages memory. The engine allocates memory for values, keeps reachable values available and reclaims memory that is no longer reachable through garbage collection. Developers still need to manage references and external resources carefully.

## 1. Memory lifecycle
1. Allocate memory when values, objects or functions are created.
2. Read and modify values during execution.
3. Reclaim unreachable allocations when the garbage collector runs.

## 2. Stack and heap
The call stack tracks active function calls and execution frames. Objects and closures are commonly represented using heap allocations. Exact storage is engine-dependent: primitives are not always on the stack, and optimizations may eliminate allocations.
```js
function run() {
  const user = { name: 'Aman' };
  return user;
}
const result = run();
```
The function frame finishes, but the returned object remains reachable through result.

## 3. References and closures
```js
function createCounter() {
  let count = 0;
  return () => ++count;
}
let counter = createCounter();
counter(); // 1
counter = null;
```
A reachable closure can retain its captured environment. Once no reachable references remain, that environment may be collected.

## 4. Weak collections
```js
const metadata = new WeakMap();
let node = document.createElement('div');
metadata.set(node, { active: true });
node = null;
```
WeakMap does not keep its key alive solely through the entry. Collection timing is not guaranteed.

## 5. Frontend memory management
- Clean up timers, listeners and subscriptions when components unmount.
- Abort obsolete requests when supported.
- Bound caches and avoid retaining detached DOM nodes.
- Revoke object URLs when no longer needed.
- Use DevTools heap snapshots and allocation profiling to investigate growth.

## Important Points to Remember
- Assigning null removes one reference; it does not force garbage collection.
- Memory usage can temporarily increase without a leak.
- Garbage collection does not replace explicit cleanup of external resources.

## Common Follow-up Questions
**Can JavaScript have memory leaks despite GC?** Yes, reachable but unused objects cannot normally be reclaimed.

**What happens when a function returns?** Its active frame ends, but captured or returned values may remain reachable.

**Can we force GC?** Not through a standard browser JavaScript API.
