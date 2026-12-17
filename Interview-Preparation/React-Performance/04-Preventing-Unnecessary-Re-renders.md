# Preventing Unnecessary Re-renders

## Overview
The goal is not to eliminate all renders, but to avoid expensive work that does not improve the UI. Start by identifying the bottleneck, then improve state ownership, component boundaries and reference stability.

## 1. State colocation
```jsx
function SearchBox() {
  const [text, setText] = useState('');
  return <input value={text} onChange={e => setText(e.target.value)} />;
}
function Dashboard() {
  return <><SearchBox /><HeavyChart /></>;
}
```
Typing updates SearchBox rather than the entire dashboard. If the chart actually depends on the query, lift only the necessary state and consider deferred rendering.

## 2. Composition
```jsx
function Expandable({ children }) {
  const [open, setOpen] = useState(false);
  return <><button onClick={() => setOpen(v => !v)}>Toggle</button>
    <section hidden={!open}>{children}</section></>;
}
function Page() {
  return <Expandable><HeavyChart /></Expandable>;
}
```
When only Expandable updates, children can retain the same element identity. Keeping the section mounted also preserves its state. Conditional removal would unmount it.

## 3. Stable props and derived state
Use memo for expensive children, useMemo for expensive derived arrays, and useCallback when stable function identity matters. Avoid copying derived values into state with an effect: it adds an unnecessary render and can create inconsistent data.
```jsx
// Prefer deriving directly (memoize only if expensive):
const active = users.filter(user => user.active);
```

## 4. Large lists and stores
Virtualize thousands of rows. Subscribe to the smallest necessary store slice with an appropriate equality strategy. Split contexts by update frequency. Avoid passing entire large objects to every row when only a few fields are needed.

## 5. Practical debugging sequence
1. Reproduce a slow interaction with realistic data.
2. Record React Profiler and browser Performance traces.
3. Identify whether rendering, layout, network or JavaScript computation dominates.
4. Apply the smallest targeted fix.
5. Measure again and verify correctness.

## Important Points to Remember
- Do not mutate state to avoid rendering.
- Do not create component definitions inside render; identity changes can reset state.
- Automatic batching reduces commits, not all expensive work.
- Memoization cannot fix expensive synchronous event handlers.

## Common Follow-up Questions
**How would you optimize a dashboard with frequent input updates?** Colocate input state, stabilize chart props, defer expensive results and virtualize large tables.

**Is a render always a performance problem?** No; measure its cost.

**Why avoid derived state in effects?** It creates an extra update when the value can be calculated during render.
