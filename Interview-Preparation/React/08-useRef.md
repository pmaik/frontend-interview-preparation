# useRef

## Overview
useRef returns a stable mutable object with a current property. Its value persists across renders, and changing it does not schedule rendering. It is useful for DOM access and storing information that is not needed to display UI.

## 1. DOM references
```jsx
function Search() {
  const inputRef = useRef(null);
  return <><input ref={inputRef} /><button onClick={() => inputRef.current?.focus()}>Focus</button></>;
}
```
React sets the DOM ref during commit and clears it when the node is removed.

## 2. Storing timer IDs
```jsx
const timer = useRef(null);
function schedule() {
  clearTimeout(timer.current);
  timer.current = setTimeout(save, 300);
}
useEffect(() => () => clearTimeout(timer.current), []);
```
A ref persists without triggering a render, unlike a local variable that is recreated on every render.

## 3. State vs ref
| State | Ref |
|---|---|
| Used for visible UI | Used for mutable non-visual information |
| Setter schedules render | Mutation does not schedule render |
| Snapshot per render | Same object across renders |

## 4. Previous committed value
```jsx
function usePrevious(value) {
  const ref = useRef(undefined);
  const previous = ref.current;
  useEffect(() => { ref.current = value; }, [value]);
  return previous;
}
```
This common interview pattern tracks the last effect-synchronized value, but reading refs during render is discouraged in modern React because it can conflict with rendering purity. Prefer explicit state when previous values affect rendering.

## 5. Exposing an imperative API
In React 19, function components can receive ref as a prop. Earlier versions commonly use forwardRef.
```jsx
function Input({ ref }) {
  const inner = useRef(null);
  useImperativeHandle(ref, () => ({ focus: () => inner.current?.focus() }), []);
  return <input ref={inner} />;
}
```

## Important Points to Remember
Avoid reading or writing ref.current during render except predictable initialization. Refs do not replace state or effect cleanup. Use refs for focus, scrolling, timers and imperative integrations.

## Common Follow-up Questions
**useRef vs createRef?** useRef preserves the same object across function component renders; createRef creates a new object each call.

**Does changing a ref trigger an effect?** Not by itself, because it does not schedule a render.
