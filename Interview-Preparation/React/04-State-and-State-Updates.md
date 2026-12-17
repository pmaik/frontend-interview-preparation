# State and State Updates

## Overview
State is React-managed component memory. Each render receives a snapshot of state. Calling a setter requests another render rather than changing the state variable in the currently executing function.

## 1. State snapshots
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  function handleClick() {
    setCount(count + 1);
    console.log(count); // 0 on first click
  }
  return <button onClick={handleClick}>{count}</button>;
}
```
The handler closes over the snapshot from its render. Even a later timer created by that handler sees the same captured value.

## 2. Update queues and batching
```jsx
setCount(count + 1);
setCount(count + 1);
setCount(count + 1); // increments once
```
All three replacements use the same snapshot. Use updater functions when the next state depends on previous state:
```jsx
setCount(c => c + 1);
setCount(c => c + 1);
setCount(c => c + 1); // increments three times
```
React processes queued updates in order. React 18+ with createRoot automatically batches many updates, including those in promises and timers. Separate intentional events are not necessarily batched together.

## 3. Immutable updates
```jsx
setUser(prev => ({ ...prev, address: { ...prev.address, city: 'Delhi' } }));
setItems(prev => prev.map(item => item.id === id ? { ...item, done: true } : item));
```
Copy every changed level. Mutating an existing object can corrupt earlier snapshots and defeat reference-based optimizations. React uses Object.is for state equality bailouts.

## 4. Derived state and state design
```jsx
const [query, setQuery] = useState('');
const filtered = users.filter(u => u.name.includes(query));
```
Do not store filtered results in state and synchronize them with an effect unless there is a separate reason. Keep the minimal source of truth. Lift shared state to the closest common parent; keep local state near its consumers.

## 5. State identity
State is associated with a component's position, type and key in the tree. Changing a key intentionally resets state:
```jsx
<Editor key={documentId} documentId={documentId} />
```

## Important Points to Remember
- Setters do not return promises; awaiting one does not wait for a commit.
- Updater functions must be pure; development Strict Mode may invoke them twice.
- State updates can be prioritized and batched.
- useState replaces values; class setState shallow-merges object updates.

## Common Follow-up Questions
**Why does console.log show old state?** It reads the current render snapshot.

**How do you update state based on previous state?** Pass a functional updater.

**Does setting the same value always render children?** React can bail out using Object.is, though it may call the component before skipping its children.
