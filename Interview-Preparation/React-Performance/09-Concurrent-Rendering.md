# Concurrent Rendering

## Overview
Concurrent rendering allows React to prepare UI updates in an interruptible manner. React can prioritize urgent interactions over less urgent rendering, pause or restart render work, and commit a consistent result. It does not mean components execute in parallel on multiple threads.

## 1. Why it matters
A large filtered table can make typing feel slow if every keystroke requires expensive rendering. React can mark the result update as a transition, allowing urgent input updates to take precedence.

```jsx
function Search({ rows }) {
  const [input, setInput] = useState('');
  const [query, setQuery] = useState('');
  const [pending, startTransition] = useTransition();
  function change(e) {
    const value = e.target.value;
    setInput(value);
    startTransition(() => setQuery(value));
  }
  return <><input value={input} onChange={change} />
    {pending && <span>Updating...</span>}
    <Results rows={rows} query={query} /></>;
}
```
Memoizing Results with stable props can help it skip urgent renders when query has not changed.

## 2. Fiber and priorities
Fiber represents React's units of work. React tracks update priorities using internal lanes and schedules render work accordingly. During concurrent rendering it can yield between units of work, process urgent updates, then restart or resume work as appropriate. These implementation details are not public APIs.

## 3. Render vs commit
Render work may be interrupted or abandoned. The commit phase applies the chosen result synchronously; React does not expose a partially committed tree as a normal concurrent render. Components must remain pure because render work may execute more than once.

## 4. What concurrency cannot solve
```js
startTransition(() => {
  const result = expensiveSynchronousCalculation();
  setResult(result);
});
```
The callback runs immediately. The calculation still blocks the main thread. Move heavy CPU work to a worker, chunk it, or optimize the algorithm. React cannot interrupt arbitrary JavaScript in the middle of a component function.

## Important Points to Remember
- React 18 introduced concurrent features through modern roots and APIs such as transitions.
- Not every update is interruptible; urgent updates can be synchronous.
- Suspense integrates with transitions to preserve already visible UI where possible.
- External stores should use useSyncExternalStore for consistent snapshots.

## Common Follow-up Questions
**Is concurrent rendering multithreading?** No.

**Can React interrupt commit?** The commit itself is synchronous.

**Does concurrency reduce total computation?** Not necessarily; discarded work can increase it, while responsiveness improves.

**Why must rendering be pure?** React may restart or abandon it without committing.
