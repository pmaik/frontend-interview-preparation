# React Memoization

## Overview
Memoization reuses a previous result when its inputs have not changed. React.memo can skip a component render caused by its parent when its props are unchanged. useMemo caches a calculation and useCallback caches a function reference. These are performance optimizations, not correctness guarantees.

## 1. React.memo
```jsx
const Chart = memo(function Chart({ points }) {
  return <ExpensiveChart points={points} />;
});
function Dashboard({ points }) {
  const [query, setQuery] = useState('');
  return <><input value={query} onChange={e => setQuery(e.target.value)} /><Chart points={points} /></>;
}
```
If points keeps the same reference, typing can avoid rendering Chart. By default memo compares each prop with Object.is, not a recursive deep comparison.

## 2. Reference equality
```js
Object.is({}, {}); // false
Object.is([], []); // false
Object.is(1, 1); // true
```
Inline objects, arrays and callbacks usually have new identities on each render. A single always-new prop can defeat memoization. Passing primitive props or stable references can help.

## 3. Custom comparison
```jsx
const Row = memo(function Row({ id, label, onSelect }) {
  return <button onClick={() => onSelect(id)}>{label}</button>;
}, (prev, next) => prev.id === next.id &&
  prev.label === next.label && prev.onSelect === next.onSelect);
```
Return true only when the new props produce equivalent output and behavior. Ignoring a changed callback may retain a stale closure. Deep comparisons can cost more than rendering.

## 4. Comparison
| Tool | Caches/skips | Typical use |
|---|---|---|
| memo | Parent-driven component render | Expensive chart or row |
| useMemo | Calculated value | Filtered dataset |
| useCallback | Function identity | Callback passed to memoized child |

## 5. When not to use memo
Cheap components, frequently changing props, or components with no measurable rendering issue may not benefit. Memoization adds comparisons, retained references and maintenance complexity. Profile first.

## Important Points to Remember
- Own state and consumed context can still cause memoized components to render.
- React can render a memoized component when needed.
- Define memoized components outside their parents to preserve identity.
- React Compiler can automate many memoization opportunities when enabled.

## Common Follow-up Questions
**Does memo perform deep equality?** No, default comparison is per-prop Object.is.

**Does memo cache DOM nodes?** No, it enables render bailouts.

**Does memo prevent all child rendering?** No, child state and context updates still work.

**Why might memo make performance worse?** Comparison overhead can exceed the saved render cost.
