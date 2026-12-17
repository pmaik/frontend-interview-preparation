# React Re-rendering

## Overview
A re-render means React calls a component again to calculate its next UI. It does not necessarily mean the DOM changes. React compares the new output with the previous tree and commits only necessary host updates.

## 1. What triggers rendering?
- Initial mount.
- A state update in the component.
- A parent rendering its children, unless React can bail out.
- A change in a context the component consumes.
- An external store subscription notifying React of a changed snapshot.

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  return <><button onClick={() => setCount(c => c + 1)}>{count}</button><Child /></>;
}
function Child() {
  console.log('Child render');
  return <p>Static content</p>;
}
```
Child normally renders whenever Parent renders, even though it receives no props. Its DOM need not change. Wrapping Child in memo can avoid this work.

## 2. Render vs commit vs remount
| Concept | Meaning |
|---|---|
| Render | Calculate the next UI; must be pure |
| Commit | Apply changes and run commit-related work |
| Remount | Replace component identity; reset local state and effects |

Changing a key or component type can cause remounting. Ordinary re-rendering preserves state at the same identity.

## 3. State equality and references
```jsx
setCount(count); // React can skip an identical state update
setUser({ ...user }); // new object identity, even with identical fields
```
React uses Object.is for state equality. Mutating an object and passing the same reference can prevent the expected update. React may still call a component before discarding an unchanged result.

## 4. Debugging a dashboard
Record a typing or filtering interaction in React DevTools Profiler. Identify expensive chart/table renders, inspect changing props and context, and move transient input state closer to its owner. Memoize expensive children only when their inputs are stable. Compare before and after under similar conditions.

## Important Points to Remember
- Render logs in development may appear twice due to Strict Mode.
- A child state update does not inherently re-render its parent.
- Rendering can be restarted or discarded; do not perform side effects during render.
- A memoized parent does not block a child's own state or context updates.

## Common Follow-up Questions
**Does changing a ref trigger a render?** No.

**Does every render update the DOM?** No, reconciliation may find no host changes.

**Do changed props trigger a render independently?** Props are supplied through parent rendering; memo compares them to decide whether to skip work.

**Can a component render without committing?** Yes, React may abandon render work.
