# useTransition

## Overview
useTransition marks state updates as non-urgent transitions and exposes an isPending flag. It helps keep urgent interactions responsive while React renders expensive UI updates in the background.

## 1. Practical example
```jsx
const Results = memo(function Results({ query, rows }) {
  const filtered = rows.filter(r => r.name.includes(query));
  return <Table rows={filtered} />;
});
function Search({ rows }) {
  const [input, setInput] = useState('');
  const [query, setQuery] = useState('');
  const [isPending, startTransition] = useTransition();
  function handleChange(e) {
    const value = e.target.value;
    setInput(value); // urgent
    startTransition(() => setQuery(value)); // non-urgent
  }
  return <><input value={input} onChange={handleChange} />
    {isPending && <p>Updating results...</p>}
    <Results query={query} rows={rows} /></>;
}
```
The controlled input updates urgently. React can interrupt the transition render if the user types again. Memoized Results can skip the urgent render if its props remain stable.

## 2. React 19 asynchronous Actions
```jsx
const [pending, startTransition] = useTransition();
function save() {
  startTransition(async () => {
    const updated = await saveProfile();
    startTransition(() => setProfile(updated));
  });
}
```
React 19 supports async transition Actions and pending tracking. State updates after await currently need another startTransition to be marked as transitions. For multiple overlapping requests, handle ordering or use appropriate Action abstractions; transitions alone do not guarantee response order.

## 3. useTransition vs startTransition
The standalone startTransition API marks updates without exposing pending state. useTransition provides both a start function and pending status inside a component.

## 4. Comparison with debounce
Debounce delays invocation until a quiet period. A transition schedules rendering with lower urgency and has no fixed delay. It does not reduce API calls by itself.

## Important Points to Remember
- Do not use a transition to control the text input's own value.
- The startTransition callback executes immediately.
- It does not move computations to another thread or cancel network requests.
- Use transitions for tab navigation, expensive filters and non-urgent view changes.

## Common Follow-up Questions
**Does startTransition delay execution by a fixed time?** No.

**Does it make a slow algorithm faster?** No, it improves scheduling of React rendering.

**Can transitions prevent a Suspense fallback?** They can keep already revealed content visible during certain updates.

**When use debounce instead?** When reducing invocation frequency, such as API searches.
