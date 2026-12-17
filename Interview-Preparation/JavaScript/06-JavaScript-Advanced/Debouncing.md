# Debouncing

## Overview
Debouncing delays function execution until calls stop for a specified duration. It is useful when only the final action matters, such as a search input or autosave after typing.

## 1. How it works
For a 300 ms delay, calls at 0, 100 and 200 ms reset the timer. The final callback becomes eligible at 500 ms. Actual execution may be later if the main thread is busy.

## 2. Implementation
```js
function debounce(fn, delay) {
  let timer;
  function debounced(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = undefined;
      fn.apply(this, args);
    }, delay);
  }
  debounced.cancel = () => {
    clearTimeout(timer);
    timer = undefined;
  };
  return debounced;
}
```
Closure stores the timer. A normal wrapper function preserves call-time this, and the arrow callback captures it. Latest arguments are used.

## 3. React example
```jsx
function Search() {
  const [query, setQuery] = useState('');
  const [debouncedQuery, setDebouncedQuery] = useState('');
  useEffect(() => {
    const id = setTimeout(() => setDebouncedQuery(query), 300);
    return () => clearTimeout(id);
  }, [query]);
  // Fetch using debouncedQuery; cancel stale requests separately.
  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```
Update input immediately; debounce the expensive work, not the controlled input state.

## 4. Leading vs trailing
Trailing runs after calls stop. Leading runs immediately at the beginning of a burst. Production utilities may support both, cancel, flush and maxWait to avoid indefinite postponement.

## Important Points to Remember
- Creating a new debounced wrapper on every event loses shared timer state.
- Debounce does not cancel a request already started; use AbortController or stale-result guards.
- Continuous events may postpone trailing execution indefinitely without maxWait.
- useDeferredValue is not a fixed-delay debounce.

## Common Follow-up Questions
**Debounce vs throttle?** Debounce waits for quiet; throttle limits execution frequency during ongoing events.

**Why use closure?** To preserve the timer across calls.

**What is time complexity?** O(1) scheduling work per call, excluding the wrapped function.
