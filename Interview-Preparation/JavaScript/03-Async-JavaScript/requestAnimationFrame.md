# requestAnimationFrame

## Overview
requestAnimationFrame schedules a callback before an upcoming browser repaint, making it useful for visual animation.

## How Does It Work? — Example
```js
let start, id;
function animate(timestamp) {
  start ??= timestamp;
  const progress = Math.min((timestamp - start) / 1000, 1);
  element.style.transform = `translateX(${progress * 200}px)`;
  if (progress < 1) id = requestAnimationFrame(animate);
}
id = requestAnimationFrame(animate);
// cancelAnimationFrame(id) to stop
```

## How Does It Work?
The browser invokes registered callbacks during rendering updates before repaint. The timestamp represents the frame time, allowing animations to progress consistently across displays with different refresh rates.

## Practical Use Case: Coalescing Scroll Updates
```js
let scheduled = false;
window.addEventListener('scroll', () => {
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(() => {
    scheduled = false;
    updateVisuals(window.scrollY);
  });
}, { passive: true });
```
This coalesces pending visual updates into a frame; it is not a guaranteed lower-frequency throttle. Remove listeners and cancel pending frames when a component unmounts.

## Performance Considerations
Prefer transform and opacity for suitable animations. Avoid repeatedly mixing layout reads and writes, which can trigger forced layout. rAF does not make heavy work free: expensive callbacks can still drop frames.

**Can rAF run at 120 Hz?** Yes, depending on the display and browser scheduling. Use elapsed time rather than fixed movement per frame.


## Important Points to Remember
It is one-shot; request another frame for continuous animation. Usually paused in background tabs. Use timestamps rather than assuming 60 FPS. Keep callbacks short and avoid layout thrashing.

## Common Follow-up Questions
Is rAF a microtask? No, it runs during rendering steps. Why not setInterval? Timers are not synchronized with repaint.
