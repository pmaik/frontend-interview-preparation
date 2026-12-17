# Strict Mode

## Overview
Strict Mode is a development-only React tool that helps detect impure rendering, missing effect cleanup and other unsafe patterns. It does not add visible DOM elements and its extra checks do not run in production.

```jsx
createRoot(document.getElementById('root')).render(
  <StrictMode><App /></StrictMode>
);
```

## 1. Extra rendering checks
React can call component bodies, state initializers, updater functions and other functions expected to be pure an extra time in development. This exposes mutations and side effects.

```jsx
function List({ items }) {
  const copy = [...items];
  copy.push({ id: 'new', name: 'New' });
  return copy.map(item => <p key={item.id}>{item.name}</p>);
}
```
Copy props instead of mutating them during render.

## 2. Effect cleanup checks
```jsx
useEffect(() => {
  const connection = connect(roomId);
  return () => connection.disconnect();
}, [roomId]);
```
With root-level Strict Mode, React runs an extra setup-cleanup-setup cycle on initial mount in development. This tests whether cleanup mirrors setup. When Strict Mode is enabled only for a subtree, initial effect replay has additional constraints.

## 3. Ref callbacks
Strict Mode can also rerun ref callbacks to detect missing cleanup. React 19 supports returning cleanup from ref callbacks.

## Important Points to Remember
- Do not disable Strict Mode merely to hide duplicate logs or requests.
- Avoid a ref flag that prevents effect setup without fixing cleanup.
- Event handlers are not automatically invoked twice by Strict Mode.
- Effects can legitimately run again in production after dependency changes or remounting.
- Use cancellation or ignore stale results for requests; use a cache when deduplication is required.

## Common Follow-up Questions
**Why does useEffect with [] run twice in development?** Root Strict Mode tests setup and cleanup with an extra cycle.

**Does Strict Mode double production renders?** No, its extra checks are development-only.

**Is Strict Mode the same as JavaScript strict mode?** No, they are unrelated features.
