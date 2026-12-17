# React Hooks

## Overview
Hooks are React functions that allow function components to use state, effects, context, refs and other React features. Custom hooks let us reuse stateful logic without sharing the actual state between callers.

## 1. Rules of Hooks
Call ordinary hooks at the top level of a function component or custom hook, not inside loops, conditions, nested functions or after conditional early returns. React relies on consistent hook order to associate hook state with a component instance.
```jsx
function Profile({ enabled }) {
  const [name, setName] = useState('');
  useEffect(() => {
    if (!enabled) return;
    // synchronize with external system
  }, [enabled]);
  return <p>{name}</p>;
}
```
React 19's `use` API is a special exception: it can be called in conditions and loops, but must still be used inside a component or hook and not inside try/catch.

## 2. Major hooks
| Hook | Purpose |
|---|---|
| useState | Local state |
| useReducer | State transitions with actions |
| useEffect | Synchronize external systems |
| useLayoutEffect | Layout measurement before paint |
| useRef | Persistent mutable value / DOM reference |
| useContext | Read nearest provider value |
| useMemo | Cache calculation |
| useCallback | Cache function identity |
| useTransition | Mark updates as non-urgent |
| useDeferredValue | Defer rendering a value |
| useId | Accessible stable IDs |
| useSyncExternalStore | Subscribe to external stores consistently |
| useImperativeHandle | Customize exposed ref handle |

## 3. Dependencies and closures
Hooks capture values from their render. Dependency arrays for effects and memoization describe reactive values used by the callback. React compares dependencies using Object.is. Missing dependencies can create stale closures; adding freshly created objects can cause repeated work.

## 4. Custom hooks
```jsx
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  return [value, () => setValue(v => !v)];
}
```
Each invocation has independent state. Hooks share logic, not automatically state.

## Important Points to Remember
- Hooks are not lifecycle methods; effects model synchronization.
- Do not use memoization for correctness.
- Enable the React Hooks ESLint rules.
- Strict Mode checks help reveal impure rendering and missing cleanup.

## Common Follow-up Questions
**Why can't hooks be conditional?** Conditional calls can change the order React uses to associate hook state.

**Can hooks be called in event handlers?** No; call hooks during rendering and use their returned values in handlers.
