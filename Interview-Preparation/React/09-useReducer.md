# useReducer

## Overview
useReducer manages state using a reducer function. A component dispatches actions describing what happened, and the reducer calculates the next state. It is useful when several state fields change together or transitions are complex.

## 1. Example
```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'add': return { ...state, items: [...state.items, action.item] };
    case 'remove': return { ...state, items: state.items.filter(i => i.id !== action.id) };
    case 'reset': return { items: [] };
    default: throw new Error('Unknown action');
  }
}
function Cart() {
  const [state, dispatch] = useReducer(reducer, { items: [] });
  return <button onClick={() => dispatch({ type: 'reset' })}>{state.items.length}</button>;
}
```
Dispatch queues an update. The reducer receives pending state and the action, then returns the next state. Dispatch has stable identity.

## 2. Lazy initialization
```jsx
const [state, dispatch] = useReducer(reducer, initialItems, items => ({ items }));
```
The third argument initializes state. Reducers and initializers must be pure. Do not fetch, generate random IDs or mutate existing state inside the reducer; prepare action data in handlers instead.

## 3. useState vs useReducer vs Redux
| useState | useReducer | Redux Toolkit |
|---|---|---|
| Simple local state | Complex local transitions | External shared store |
| Setter/updater | Dispatch/action | Dispatch/action and selectors |
| Minimal setup | Explicit transition logic | Middleware and DevTools ecosystem |

## 4. Combining with context
A provider can expose reducer state and dispatch to distant consumers. Separate state and dispatch contexts so dispatch-only consumers do not receive state context updates. This does not automatically prevent ordinary parent-driven renders.

## Important Points to Remember
- Return new objects for changed state; return existing state for a no-op.
- Reducers are easy to test independently.
- useReducer does not automatically make state global or improve performance.
- Strict Mode may call reducers twice in development to detect impurity.

## Common Follow-up Questions
**Can a reducer be async?** No; it must synchronously return next state. Perform asynchronous work outside it and dispatch results.

**When would you choose it for a form?** When multiple fields, validation and workflow transitions need centralized logic.
