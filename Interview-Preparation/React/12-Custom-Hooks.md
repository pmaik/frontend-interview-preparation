# Custom Hooks

## Overview
A custom hook is a function whose name starts with use and that can call other hooks. It extracts reusable stateful logic from components while allowing each caller to maintain its own state.

## 1. Debounced value
```jsx
function useDebouncedValue(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
function Search() {
  const [query, setQuery] = useState('');
  const debounced = useDebouncedValue(query);
  // Use debounced as a query key for fetching results.
  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```
The timer is replaced when value changes. Cleanup prevents obsolete timers from running after unmount.

## 2. Reusable subscription
```jsx
function useOnlineStatus() {
  return useSyncExternalStore(subscribe, getSnapshot, () => true);
}
function subscribe(callback) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}
function getSnapshot() { return navigator.onLine; }
```
useSyncExternalStore is designed for external subscriptions and consistent snapshots. The server snapshot here assumes online status until hydration. navigator.onLine is only a connectivity hint, not proof that a particular API is reachable.

## 3. Designing a good hook
Expose a small API, accept dependencies explicitly, clean up resources and avoid hiding unrelated side effects. Return an object for named values or a tuple for a small conventional pair. Keep callbacks stable when consumers need reference stability, not by default everywhere.

## 4. Custom hooks vs utilities
A utility function can be called anywhere and should not call hooks. A custom hook follows the Rules of Hooks. A hook is not a component and does not need to return JSX.

## Important Points to Remember
- Each call has independent state unless it explicitly connects to shared context or a store.
- Avoid generic lifecycle wrappers that hide reactive dependencies.
- Test observable behavior using a component or renderHook.

## Common Follow-up Questions
**Do custom hooks prevent re-renders?** No. State updates inside a hook schedule rendering of its owning component.

**Can two components share state by calling the same hook?** Not automatically; they need a shared source of truth.
