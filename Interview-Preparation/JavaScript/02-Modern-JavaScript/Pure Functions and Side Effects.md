# Pure Functions and Side Effects

## Overview
A pure function produces the same result for the same inputs and does not cause observable side effects. It does not depend on changing external state or modify anything outside its own local computation.

A side effect is an observable interaction beyond returning a value, such as modifying an external variable, changing the DOM, writing to storage, logging or making an API request.

Pure functions make applications easier to test, debug and reason about. Side effects are necessary in real applications, but should be managed explicitly.

## 1. Pure functions
```js
function add(a, b) {
  return a + b;
}
add(2, 3); // 5
add(2, 3); // 5
```
The result depends only on the supplied numbers and nothing external is changed.

### Local mutation can still be pure
```js
function doubleNumbers(numbers) {
  const result = [];
  for (const n of numbers) {
    result.push(n * 2);
  }
  return result;
}
```
Mutating a newly created local array does not modify the caller's data. Purity does not mean every local variable must be immutable.

## 2. Impure functions
### Modifying external state
```js
let count = 0;
function increment() {
  return ++count;
}
```
Repeated calls return different results and modify external state.

### Reading changing external state
```js
let taxRate = 0.18;
function calculateTax(price) {
  return price * taxRate;
}
```
The same price can produce different results if taxRate changes. Reading changing state makes the function impure even if it does not write anything.

Pure alternative:
```js
function calculateTax(price, taxRate) {
  return price * taxRate;
}
```

### Nondeterministic values
```js
function createId() {
  return Math.random();
}
```
Math.random and Date.now depend on state outside the supplied arguments. Inject a generated value or dependency when useful for testing.

## 3. Mutation vs immutable updates
Impure:
```js
function addUser(users, user) {
  users.push(user);
  return users;
}
```
Pure alternative for ordinary data:
```js
function addUser(users, user) {
  return [...users, user];
}
```
Nested updates:
```js
function updateCity(user, city) {
  return {
    ...user,
    address: { ...user.address, city }
  };
}
```
Spread is shallow. Copy each modified level rather than mutating shared nested objects.

### Sorting
```js
const sorted = [...numbers].sort((a, b) => a - b);
// Or in modern JavaScript:
const sorted2 = numbers.toSorted((a, b) => a - b);
```
Array.sort mutates its receiver; toSorted returns a new array.

## 4. Why purity matters in React
React expects rendering to be pure: the same props, state and context should produce equivalent UI, and rendering should not mutate external data or trigger side effects.

```jsx
function CartTotal({ items }) {
  const total = items.reduce(
    (sum, item) => sum + item.price * item.quantity, 0
  );
  return <p>Total: {total}</p>;
}
```
The total is derived during render without an effect or extra state.

Incorrect:
```jsx
let renderCount = 0;
function Counter() {
  renderCount++;
  return <p>{renderCount}</p>;
}
```
React may render components multiple times or abandon rendering work. External mutation during render can create inconsistent behavior.

## 5. Managing side effects in React
### Event handlers
```jsx
function SaveButton({ save }) {
  return <button onClick={() => save()}>Save</button>;
}
```
A user-triggered operation belongs in an event handler when it is caused by that interaction.

### Effects for external synchronization
```jsx
useEffect(() => {
  function handleResize() {
    console.log(window.innerWidth);
  }
  window.addEventListener('resize', handleResize);
  return () => window.removeEventListener('resize', handleResize);
}, []);
```
Effects synchronize with external systems after commit. Cleanup removes the subscription.

Do not use effects merely to calculate values that can be derived during render. Framework data loaders or query libraries may be better choices for server data fetching.

### Strict Mode
In development, React Strict Mode may invoke render logic and certain updater functions extra times and run an additional effect setup/cleanup cycle to reveal impurities and missing cleanup. This is not a guarantee that every component renders exactly twice in production.

## 6. Pure reducers
```js
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + 1 };
    default:
      return state;
  }
}
```
Reducers should calculate next state from current state and action. API calls and other side effects belong outside reducers.

Redux Toolkit uses Immer, which allows mutation-like syntax on drafts while producing immutable state updates. That does not permit arbitrary side effects inside reducers.

## 7. Referential transparency and memoization
Referential transparency means an expression can be replaced with its result without changing observable program behavior, subject to JavaScript's identity semantics.

```js
const square = n => n * n;
square(4) + square(4); // 32
```
Pure calculations are good candidates for memoization. However, memoization still requires appropriate cache keys and can consume memory. React.useMemo is a performance optimization, not a correctness guarantee.

Returning a new object each time can still be considered a pure data transformation, even though the objects have different reference identities.

## 8. Comparison
| Pure function | Impure function |
|---|---|
| Result depends on inputs | May depend on external state |
| No observable side effects | May produce side effects |
| Easier isolated testing | May require mocks or environment setup |
| Example: calculate total | Example: send API request |

## 9. Practical architecture: pure core, effectful boundary
```js
function buildPayload(form) {
  return { name: form.name.trim(), email: form.email.trim() };
}
async function submitForm(form) {
  const payload = buildPayload(form);
  const response = await fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload)
  });
  if (!response.ok) throw new Error('Save failed');
  return response.json();
}
```
Keep data transformation separate from network interaction. The pure part can be tested without mocking fetch.

## Important Points to Remember
- Determinism alone is not sufficient: a function that always logs and returns 5 still has a side effect.
- Reading a stable constant is not the same as reading changing external state.
- Local mutation of fresh data can be pure.
- Array.map is not automatically pure if its callback mutates external data.
- Async functions are not inherently impure, but I/O usually is.
- Pure functions do not automatically make an application faster.
- Side effects are not bad; uncontrolled side effects are the problem.

## Common Follow-up Questions
**Is console.log a side effect?** Yes, it produces observable output.

**Is Math.random pure?** No, its result is not determined by supplied inputs.

**Can a function return an object and still be pure?** Yes, creating fresh data is a normal pure transformation.

**Why should React render be pure?** React may repeat, interrupt or discard rendering work; purity keeps the UI predictable.

**Is useEffect always required for side effects?** No. User-triggered effects often belong in event handlers.

**What is the difference between purity and immutability?** Purity describes function behavior; immutability describes whether data is changed.

**Are Redux reducers pure?** They should be. Redux Toolkit's Immer drafts support immutable updates with mutation-like syntax.

**Can a function be deterministic but impure?** Yes. A function that returns the same value but writes to localStorage is impure.
