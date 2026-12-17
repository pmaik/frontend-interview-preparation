# useEffect

## Overview
useEffect synchronizes a component with an external system, such as a network request, subscription, timer or browser API. Effects run after a commit, not during rendering. They are not intended for ordinary derived values or user actions that belong in event handlers.

## 1. Dependencies and lifecycle
```jsx
useEffect(() => {
  const connection = connect(roomId);
  return () => connection.disconnect();
}, [roomId]);
```
React runs setup after the initial commit. When roomId changes, it cleans up the previous setup before running the new one. On unmount it cleans up again.

| Dependency argument | Behavior |
|---|---|
| omitted | After every committed render of this component |
| [] | Initial setup, cleanup on unmount (extra development checks possible) |
| [a, b] | Initial setup and when dependencies change |

React compares dependencies using Object.is. Include every reactive value read by the effect. Module-level constants and stable setters do not need to be dependencies.

## 2. Stale closures
```jsx
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```
Using `setCount(count + 1)` with an empty dependency array captures the initial count. A functional updater avoids reading count in the effect. If an effect genuinely needs a changing value, include it rather than suppressing the lint warning.

## 3. Infinite loops and unstable dependencies
```jsx
useEffect(() => {
  const options = { roomId };
  const connection = connect(options);
  return () => connection.disconnect();
}, [roomId]);
```
Creating options outside the effect and including it as a dependency can reconnect on every render because the object has a new identity. Move it inside the effect when possible. An infinite loop typically requires an effect that updates state and a resulting render that changes its dependencies.

## 4. Fetching and race conditions
```jsx
useEffect(() => {
  const controller = new AbortController();
  let active = true;
  setLoading(true);
  setError(null);
  async function load() {
    try {
      const response = await fetch(`/api/users/${id}`, { signal: controller.signal });
      if (!response.ok) throw new Error('Request failed');
      const data = await response.json();
      if (active) setUser(data);
    } catch (error) {
      if (active && error.name !== 'AbortError') setError(error);
    } finally {
      if (active) setLoading(false);
    }
  }
  load();
  return () => {
    active = false;
    controller.abort();
  };
}, [id]);
```
If id changes quickly, an older response could overwrite the latest result. Cleanup cancels supported work and the active flag prevents obsolete results from updating state. The effect callback itself must not be async because React expects a cleanup function or undefined, not a Promise. For production server state, a query library or framework loader may provide caching, deduplication and retries.

## 5. When not to use an effect
```jsx
const fullName = `${firstName} ${lastName}`;
function handlePurchase() { submitOrder(productId); }
```
Derive fullName during render. Submit an order in the click handler, not an effect triggered by a flag. This avoids extra renders and unintended repeated actions.

## 6. Strict Mode and timing
Development Strict Mode can run setup → cleanup → setup on initial mount to expose missing cleanup (root Strict Mode behavior). Do not hide this with a ref that prevents setup. Make setup and cleanup symmetrical. Effects generally allow the browser to paint first for non-interaction updates, but timing is not an unconditional after-paint guarantee. useLayoutEffect is appropriate for visual measurement before paint. Effects do not run during server rendering.

## Important Points to Remember
- Cleanup runs before re-synchronization, not only on unmount.
- Do not mutate dependency objects or omit reactive dependencies.
- Remove unnecessary effects before optimizing them.
- An abandoned render does not run its effects.

## Common Follow-up Questions
**Why does my API call run twice in development?** Strict Mode can repeat effect setup to test cleanup. Use cancellation and appropriate request caching.

**Can an effect return a Promise?** No. Define an async function inside it.

**useEffect vs useLayoutEffect?** Layout effects run before repaint and can block it; passive effects are preferred for most external synchronization.

**How do you avoid race conditions?** Cancel obsolete requests and ignore stale results.
