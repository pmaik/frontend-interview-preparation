# useState

## Overview
useState adds local state to a function component. It returns the current render's state value and a stable setter that schedules an update.

## 1. Initialization
```jsx
const [count, setCount] = useState(0);
const [items, setItems] = useState(() => readInitialItems());
```
A lazy initializer avoids running expensive initialization on every render. It must be pure and may run twice in development Strict Mode. Changing the initial argument later does not reset existing state.

## 2. Functional updates
```jsx
function incrementThreeTimes() {
  setCount(c => c + 1);
  setCount(c => c + 1);
  setCount(c => c + 1);
}
```
React applies queued updater functions to pending state. In contrast, three `setCount(count + 1)` calls use the same snapshot.

## 3. Objects and arrays
```jsx
setForm(prev => ({ ...prev, email: 'a@example.com' }));
setItems(prev => [...prev, newItem]);
setItems(prev => prev.filter(item => item.id !== id));
```
useState replaces the whole value. Preserve unchanged fields explicitly and avoid mutation.

## 4. Stale closure example
```jsx
function handleClick() {
  setTimeout(() => setCount(c => c + 1), 1000);
}
```
A functional update reads pending state when processed rather than relying on a captured count. It does not automatically fix stale values of other variables.

## 5. Storing functions
```jsx
const [handler, setHandler] = useState(() => initialHandler);
setHandler(() => nextHandler);
```
Wrap functions because React interprets a function argument as an initializer or updater.

## Important Points to Remember
- State persists between renders, not between unmounts.
- React uses Object.is to compare old and new state.
- Avoid redundant state; derive values during render.
- A setter is not a promise and does not immediately change the local variable.

## Common Follow-up Questions
**useState vs useReducer?** useState is convenient for simple independent values; useReducer helps organize related transitions.

**How can state be reset?** Set it explicitly or change the component key to reset the entire subtree.
