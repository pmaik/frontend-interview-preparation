# Throttling

## Overview
Throttling limits how frequently a function executes. Unlike debounce, it allows periodic execution while events continue. It is useful for scroll handling, pointer movement and rate-limited UI updates.

## 1. Leading-only implementation
```js
function throttle(fn, delay) {
  let last = -Infinity;
  return function(...args) {
    const now = performance.now();
    if (now - last >= delay) {
      last = now;
      return fn.apply(this, args);
    }
  };
}
```
Calls inside the interval are ignored. The first call runs immediately; the last ignored call is not replayed.

## 2. Leading and trailing implementation
```js
function throttleTrailing(fn, delay) {
  let last = -Infinity, timer, args, context;
  function invoke() {
    last = performance.now();
    const a = args, c = context;
    args = context = undefined;
    fn.apply(c, a);
  }
  function wrapped(...next) {
    args = next; context = this;
    const remaining = delay - (performance.now() - last);
    if (remaining <= 0) {
      clearTimeout(timer); timer = undefined;
      invoke();
    } else if (timer === undefined) {
      timer = setTimeout(() => { timer = undefined; invoke(); }, remaining);
    }
  }
  wrapped.cancel = () => {
    clearTimeout(timer); timer = args = context = undefined;
    last = -Infinity;
  };
  return wrapped;
}
```
This educational implementation assumes a positive delay and ordinary browser timers. Trailing execution uses the latest arguments.

## 3. Practical use case
```jsx
useEffect(() => {
  const handler = throttleTrailing(() => setY(window.scrollY), 100);
  window.addEventListener('scroll', handler, { passive: true });
  return () => { window.removeEventListener('scroll', handler); handler.cancel(); };
}, []);
```
For visual updates aligned with rendering, requestAnimationFrame may be more appropriate.

## Comparison
| Debounce | Throttle |
|---|---|
| Wait for quiet period | Limit frequency |
| Search, autosave | Scroll, pointer updates |
| May never run during continuous input | Runs periodically during input |

## Common Follow-up Questions
**Does throttle guarantee exact intervals?** No, timer scheduling and main-thread work affect timing.

**Does throttle prevent overlapping async requests?** No. Use an in-flight guard or concurrency control if required.
