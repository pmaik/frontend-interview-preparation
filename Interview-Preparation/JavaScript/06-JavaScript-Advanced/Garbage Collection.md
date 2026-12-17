# Garbage Collection

## Overview
Garbage collection (GC) automatically reclaims memory occupied by unreachable objects. Modern JavaScript engines primarily use tracing algorithms based on reachability rather than relying only on reference counting.

## 1. Reachability
Roots include active execution contexts and reachable global objects. The collector follows strong references from roots. Objects not reachable from roots are eligible for collection.
```js
let a = { name: 'Aman' };
let b = a;
a = null; // object still reachable through b
b = null; // eligible if no other references exist
```
## 2. Mark and sweep
Conceptually:
1. Start from roots.
2. Mark reachable objects by traversing references.
3. Reclaim unmarked objects.
Some collectors also compact memory to reduce fragmentation.

## 3. Circular references
```js
function createCycle() {
  const a = {}, b = {};
  a.other = b;
  b.other = a;
}
createCycle();
```
A cycle does not prevent tracing GC from collecting objects when the entire cycle becomes unreachable. Simple reference counting alone would struggle with this case.

## 4. Modern engine optimizations
- Generational GC: many objects die young, so younger allocations can be collected more frequently.
- Incremental marking: splits work into smaller pieces.
- Concurrent and parallel collection: some work can run on other threads.
Exact algorithms and pauses vary by engine. GC can still cause UI latency.

## 5. Weak references
WeakMap and WeakSet do not strongly retain their keys or members. WeakRef and FinalizationRegistry expose limited GC-related behavior, but should not be used for essential resource cleanup because collection is nondeterministic.

## Common Follow-up Questions
**Does delete immediately free memory?** No, it removes a property reference; the value may remain reachable elsewhere.

**Why is GC timing unpredictable?** Engines choose collection based on allocation pressure and internal heuristics.

**Can GC collect circular references?** Yes, if the cycle is unreachable.
