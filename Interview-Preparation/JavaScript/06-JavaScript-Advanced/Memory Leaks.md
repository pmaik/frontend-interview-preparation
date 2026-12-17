# Memory Leaks

## Overview
A memory leak occurs when an application retains memory that it no longer needs. In JavaScript, this commonly happens because unused objects remain reachable through listeners, timers, caches or closures.

## 1. Event listeners
```jsx
useEffect(() => {
  const handler = () => setWidth(window.innerWidth);
  window.addEventListener('resize', handler);
  return () => window.removeEventListener('resize', handler);
}, []);
```
Use the same listener reference and capture flag for removal.

## 2. Timers and subscriptions
```jsx
useEffect(() => {
  const id = setInterval(refresh, 1000);
  const unsubscribe = store.subscribe(onChange);
  return () => { clearInterval(id); unsubscribe(); };
}, [refresh, onChange]);
```
Long-lived callbacks may retain component data. Keep dependencies correct and clean up before resubscribing.

## 3. Detached DOM nodes and caches
A removed DOM node can remain in memory if a global array or cache still references it. Clear unused entries, use bounded caches, or use WeakMap for object-associated metadata.

## 4. Requests and external resources
```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(url, { signal: controller.signal })
    .then(r => { if (!r.ok) throw new Error('HTTP error'); return r.json(); })
    .then(data => { if (!controller.signal.aborted) setData(data); })
    .catch(e => { if (e.name !== 'AbortError') console.error(e); });
  return () => controller.abort();
}, [url]);
```
An obsolete request is not automatically a permanent memory leak, but cancellation reduces unnecessary work and helps prevent stale updates. Also close sockets and revoke unused object URLs.

## 5. Debugging in Chrome DevTools
1. Reproduce a repeated action, such as opening and closing a modal.
2. Take a baseline heap snapshot in the Memory panel.
3. Repeat the action and allow cleanup/GC.
4. Compare snapshots for growing retained objects or detached nodes.
5. Inspect retaining paths and fix the reference keeping objects alive.
6. Repeat the measurement to verify the fix.

## Important Points to Remember
- Growing heap alone is not proof of a leak; compare retained memory after repeated operations.
- React Strict Mode can reveal missing cleanup through extra development setup/cleanup cycles.
- WeakMap is not a universal solution; other strong references can retain keys.

## Common Follow-up Questions
**What is retained size?** An estimate of memory that could be freed if an object and objects exclusively retained through it became unreachable.

**How do closures cause leaks?** Long-lived closures can keep otherwise unused captured data reachable.

**How would you investigate a production leak?** Reproduce, profile, inspect retaining paths, fix cleanup or references, and verify under repeated usage.
