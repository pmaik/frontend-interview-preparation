# useMemo and useCallback

## Overview
useMemo caches the result of a calculation between renders. useCallback caches a function reference. React compares dependencies using Object.is. Both are useful when avoiding expensive repeated work or keeping props stable for memoized children.

## 1. useMemo
```jsx
function Reports({ rows, query }) {
  const filtered = useMemo(() => rows.filter(row =>
    row.name.toLowerCase().includes(query.toLowerCase())), [rows, query]);
  return <ReportTable rows={filtered} />;
}
```
The calculation runs initially and when rows or query changes. It runs during render, so it must be pure. It does not make the first calculation faster.

## 2. useCallback
```jsx
const Row = memo(function Row({ id, onSelect }) {
  return <button onClick={() => onSelect(id)}>Select</button>;
});
function List({ ids }) {
  const [selected, setSelected] = useState([]);
  const onSelect = useCallback(id => {
    setSelected(prev => [...prev, id]);
  }, []);
  return ids.map(id => <Row key={id} id={id} onSelect={onSelect} />);
}
```
The functional updater avoids reading selected from the closure. Rows can skip parent-driven renders when id and onSelect are stable.

## 3. Stale closures
```jsx
const log = useCallback(() => console.log(count), []); // stale count
const correct = useCallback(() => console.log(count), [count]);
```
Include every reactive value read by the callback. Do not suppress dependency warnings just to keep a reference stable.

## 4. Unstable dependencies
```jsx
const options = { query };
const result = useMemo(() => search(rows, options), [rows, options]);
// Better:
const optimized = useMemo(() => search(rows, { query }), [rows, query]);
```
The first options object changes on every render, defeating the cache.

## 5. Comparison
| useMemo | useCallback |
|---|---|
| Returns calculation result | Returns function reference |
| Calls calculation during render when needed | Does not invoke supplied function |
| Useful for expensive derivations | Useful for stable callbacks |

Conceptually useCallback(fn, deps) resembles useMemo(() => fn, deps).

## Important Points to Remember
- useCallback does not stop JavaScript from creating the function expression on each render; React may return the previous reference.
- Memo caches may be discarded, for example if initial mount suspends. Do not rely on them for persistent state.
- Strict Mode may invoke useMemo calculations twice in development to detect impurity.
- For effects, prefer removing unnecessary object/function dependencies by moving their creation inside the effect when appropriate.

## Common Follow-up Questions
**Does useMemo prevent component rendering?** No, it caches a value during rendering.

**Should every callback use useCallback?** No, stable identity must provide a benefit.

**Can useMemo replace useEffect?** No, useMemo is for pure calculations, not side effects.

**Why use functional state updates?** They read the queued previous state and can reduce callback dependencies.
