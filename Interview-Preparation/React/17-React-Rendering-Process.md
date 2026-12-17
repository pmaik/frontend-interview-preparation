# React Rendering Process

## Overview
React rendering is the process of calling components to calculate the UI. It is different from committing changes to the DOM and from the browser painting pixels. React updates usually follow trigger, render and commit stages.

## 1. Trigger
Initial root rendering, state updates, parent rendering, context changes and external store subscriptions can cause React to schedule work. Changing a ref or a normal local variable does not schedule rendering.

## 2. Render phase
React calls function components, evaluates hooks and reconciles returned elements. By default, children are rendered recursively when their parent renders, unless React can bail out. Rendering must be pure because React can call components more than once or discard work.

```jsx
function Child() {
  console.log('Child render');
  return <p>Static text</p>;
}
function Parent() {
  const [count, setCount] = useState(0);
  return <><button onClick={() => setCount(c => c + 1)}>{count}</button><Child /></>;
}
```
Clicking the button normally renders Parent and Child, but the static paragraph need not change in the DOM. Development Strict Mode can produce extra logs.

## 3. Commit phase
React applies necessary DOM mutations, attaches refs and runs layout effects. Layout effects can measure the updated DOM before the browser repaints. Passive effects are scheduled separately and generally run after paint for non-interaction updates, but timing is not guaranteed in all cases.

## 4. Browser rendering
After JavaScript yields, the browser may calculate styles, perform layout, paint and composite layers. React rendering and browser rendering are distinct processes.

## 5. Bailouts and memoization
```jsx
const Child = memo(function Child({ name }) {
  return <p>{name}</p>;
});
```
React.memo can skip a parent-driven render when props compare equal using Object.is per prop. Own state and consumed context can still trigger rendering. A state update to an Object.is-equal value can also bail out; React may call the component before discarding the result.

## 6. State is a snapshot
```jsx
function handleClick() {
  setCount(count + 1);
  console.log(count); // value from this render
}
```
A setter schedules an update; it does not mutate the state variable captured by the current handler.

## Important Points to Remember
- Rendering does not mean remounting or DOM replacement.
- A child can update independently without its parent function being called.
- Never subscribe, fetch imperatively or mutate external data during ordinary render.
- Measure committed rendering with React DevTools Profiler, and browser costs with the Performance panel.

## Common Follow-up Questions
**Why does a child render when its props are unchanged?** Parent rendering normally evaluates children again unless a bailout applies.

**Can a render happen without commit?** Yes, concurrent work can be discarded.

**When should DOM measurement happen?** In an event handler or layout effect when committed DOM is required.

**Does React.memo stop context updates?** No, a component consuming changed context still updates.
