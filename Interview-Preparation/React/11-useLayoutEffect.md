# useLayoutEffect

## Overview
useLayoutEffect synchronizes with the DOM after React commits changes but before the browser repaints. It is useful when measuring layout and updating UI before the user sees an incorrect position.

## 1. Measuring a tooltip
```jsx
function Tooltip({ children }) {
  const ref = useRef(null);
  const [height, setHeight] = useState(0);
  useLayoutEffect(() => {
    setHeight(ref.current.getBoundingClientRect().height);
  }, [children]);
  return <div ref={ref} style={{ transform: `translateY(${-height}px)` }}>{children}</div>;
}
```
React commits the element, measures its height and processes the layout-effect update before paint. For size changes independent of children, consider ResizeObserver.

## 2. Comparison
| useEffect | useLayoutEffect |
|---|---|
| Usually non-blocking relative to paint | Blocks repaint until work completes |
| Fetching, subscriptions, timers | DOM measurements and visual corrections |
| Preferred default | Use only when necessary |

## Important Points to Remember
- Both support dependencies and cleanup.
- Neither runs during server rendering; layout is unavailable on the server.
- Excessive synchronous measurements and writes can hurt performance.
- useEffect is not guaranteed to run strictly after paint in every situation.

## Common Follow-up Questions
**Why not use useLayoutEffect everywhere?** It delays painting and can make the interface less responsive.

**Does it run before DOM updates?** No, setup runs after DOM mutations but before repaint.
