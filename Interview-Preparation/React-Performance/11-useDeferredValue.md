# useDeferredValue

## Overview
useDeferredValue lets a part of the UI temporarily use an older value while React prepares an updated version with lower urgency. It is useful when you receive a value but do not control the state update that produced it.

```jsx
const Results = memo(function Results({ query, rows }) {
  return <Table rows={rows.filter(r => r.name.includes(query))} />;
});
function Search({ rows }) {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);
  const stale = query !== deferredQuery;
  return <><input value={query} onChange={e => setQuery(e.target.value)} />
    <div style={{ opacity: stale ? 0.5 : 1 }}>
      <Results query={deferredQuery} rows={rows} />
    </div></>;
}
```
React first renders the urgent update with the old deferred value, then attempts a background render with the new value. memo helps Results avoid expensive work during the urgent render.

## Comparison
| useDeferredValue | useTransition | Debounce |
|---|---|---|
| Defer consumption of a value | Mark state updates | Delay invocation |
| No pending flag; compare values | isPending flag | Fixed quiet period |
| No fixed delay | No fixed delay | Configurable delay |

## Important Points to Remember
- It does not prevent network requests on each keystroke.
- Avoid passing a newly created object each render unless necessary.
- React can interrupt the background render when newer updates arrive.
- React 19 supports an optional initialValue argument for the initial render.

## Common Follow-up Questions
**Why memoize the slow child?** Otherwise it may render during the urgent update even with the same deferred value.

**Can it replace debounce?** Not for rate-limiting API requests.

**When choose it over useTransition?** When you control consumption of a value rather than its setter.
