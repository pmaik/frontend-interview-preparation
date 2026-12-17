# Promises

## Overview
A Promise represents an eventual result. It starts pending and can become fulfilled or rejected. Both final states are called settled.

## How Does It Work? — Example
```js
console.log(1);
new Promise(resolve => {
  console.log(2);
  resolve("Done");
}).then(() => console.log(3));
console.log(4); // 1, 2, 4, 3
```

## 1. States and Resolution
| State | Meaning |
|---|---|
| Pending | Outcome not yet available |
| Fulfilled | Completed successfully with a value |
| Rejected | Failed with a reason |

Resolved means the outcome is locked in, possibly by adopting another pending promise. It is not a fourth state.

```js
const inner = new Promise(resolve => setTimeout(() => resolve(10), 100));
const outer = new Promise((resolve, reject) => {
  resolve(inner);
  reject('ignored');
});
outer.then(console.log); // 10
```

## 2. Executor vs Reaction
```js
const p = new Promise(resolve => {
  console.log('executor');
  resolve(42);
});
p.then(value => console.log(value));
console.log('end');
// executor, end, 42
```
The executor starts immediately. A then handler runs as a microtask even if the promise is already fulfilled.

## 3. Thenables
A thenable is an object with a callable then property. Promise resolution adopts its eventual outcome.
```js
Promise.resolve({ then(resolve) { resolve(7); } }).then(console.log);
// 7
```

## 4. Independent Chains
```js
const p = Promise.resolve(5);
p.then(n => n * 2).then(console.log); // 10
p.then(n => n + 1).then(console.log); // 6
```
Each then creates a new promise; the original remains fulfilled with 5.

## 5. Practical API Example
```js
function getUsers(signal) {
  return fetch('/api/users', { signal }).then(response => {
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  });
}
const controller = new AbortController();
getUsers(controller.signal).catch(console.error);
// controller.abort(); // cancels supported fetch work
```

## Additional Interview Questions
**Can resolve be called multiple times?** Yes, but only the first call determines the resolution.

**What happens if a then handler returns its own resulting promise?** The resulting promise rejects with a TypeError due to self-resolution.

**Is a promise the same as a thread?** No. It represents an outcome, not a thread or a scheduling mechanism for CPU work.


## Important Points to Remember
The executor runs synchronously; reactions run asynchronously. resolve adopts promises and thenables. Only the first effective resolve or reject wins. Resolved does not always mean fulfilled. Promises do not cancel underlying operations automatically.

## Common Follow-up Questions
Are promises lazy? No. Can a settled promise change state? No.
