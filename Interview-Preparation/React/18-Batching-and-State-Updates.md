# Batching and State Updates

## Overview
Batching means React groups multiple state updates so it can process them together instead of committing a separate UI update for each setter. State setters enqueue updates, and each render sees a snapshot of state.

## 1. Direct updates vs functional updates
```jsx
// count is 0 in this render
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);
// next count: 1
```
All three expressions read the same snapshot and enqueue replacement with 1.

```jsx
setCount(c => c + 1);
setCount(c => c + 1);
setCount(c => c + 1);
// next count: 3
```
Each updater receives the pending result of the previous update. Use functional updates when the next state depends on previous state.

## 2. Mixed update queue
```jsx
// count starts at 0
setCount(count + 5);
setCount(c => c + 1);
setCount(10);
setCount(c => c * 2);
// next count: 20
```
Queue processing: replace with 5, increment to 6, replace with 10, multiply to 20.

## 3. Automatic batching
React 18 with createRoot expanded batching beyond React event handlers to updates in timers, promises and native event callbacks. React 19 continues this behavior.

```jsx
setTimeout(() => {
  setCount(c => c + 1);
  setLoading(false);
}, 100);
```
These updates are normally batched. Separate intentional user events are not combined indiscriminately. An await boundary can separate updates into different batches; do not assume all asynchronous work shares one batch.

## 4. flushSync
```jsx
import { flushSync } from 'react-dom';
flushSync(() => setOpen(true));
// DOM has been updated by this point
```
Use rarely, for example when integrating a browser or third-party API that requires an immediate DOM update. It can flush other pending work and hurt performance.

## 5. Stale closures
```jsx
setTimeout(() => setCount(c => c + 1), 1000);
```
Functional updates avoid reading an outdated count when incrementing later. They do not automatically refresh other captured variables.

## Important Points to Remember
- State setters return no promise; awaiting them does not wait for a commit.
- Updaters must be pure and can run more than once in development.
- Hook state setters replace objects rather than shallow-merging like class setState.
- Batching reduces commits but does not guarantee exactly one component invocation.
- Updates with different priorities can be processed separately.

## Common Follow-up Questions
**Why does logging immediately after a setter show old state?** The handler sees its render snapshot.

**Does React batch promise callbacks?** Normally yes with modern roots, for updates within the callback.

**When should functional updates be used?** When computing next state from pending previous state.

**Can we force an immediate DOM update?** Yes, with flushSync in rare integration cases.
