# Reflow, Repaint and Composite

## Overview
Reflow (layout) recalculates geometry, repaint updates visual drawing, and compositing combines layers into a frame. Layout changes often require paint and compositing, but visual changes may avoid layout. Some transform and opacity animations can avoid both layout and paint when appropriately composited.

## 1. Comparison
| Change | Typical rendering work |
|---|---|
| width, height, padding | Layout, paint, composite |
| color, background-color | Paint, composite |
| transform, opacity | Potentially composite only |

These are typical outcomes, not guarantees. Browser optimizations, layer promotion and dependencies affect actual work.

## 2. Forced synchronous layout
Browsers normally batch style changes. Reading geometry after invalidating layout can force the browser to calculate layout immediately.

```js
box.style.width = '200px';
console.log(box.offsetWidth); // may force layout
```
Other geometry reads such as getBoundingClientRect and offsetHeight can also force layout when necessary.

## 3. Layout thrashing
Repeatedly alternating layout reads and writes can cause many synchronous layouts.

```js
// Bad: interleaved reads and writes
for (const row of rows) {
  row.style.width = `${container.offsetWidth}px`;
}
// Better: read once, then write
const width = container.offsetWidth;
for (const row of rows) {
  row.style.width = `${width}px`;
}
```
If every row needs a separate measurement, collect all measurements first and apply writes afterward.

## 4. Smooth animations
```css
/* Prefer transform for movement when suitable */
.card { transition: transform 200ms ease; }
.card:hover { transform: translateY(-4px); }
```
Animating top or left can require layout, while transform changes visual position without changing normal layout geometry. Opacity and transform are often good candidates for compositor animations. Avoid applying will-change everywhere: extra layers consume memory and can increase compositing costs.

## 5. Practical React example
For a tooltip that needs measurement before it appears, use useLayoutEffect only when necessary to measure and position before paint. Avoid measuring every row on every render. Use ResizeObserver for size changes, and virtualize large lists. A layout effect can block painting, so keep its work small.

## 6. Debugging
Record a slow interaction in Chrome DevTools Performance. Look for repeated Layout events, forced reflow warnings and large Paint events. Enable paint flashing to inspect repainted regions. Compare traces before and after the change using the same workload.

## Important Points to Remember
- A reflow does not always affect the entire document.
- Reading geometry does not always force layout; it matters whether layout is invalidated.
- requestAnimationFrame alone does not eliminate layout thrashing; batch reads and writes.
- CSS containment and content-visibility can reduce rendering work where appropriate, but check layout and accessibility behavior.

## Common Follow-up Questions
**Does changing visibility cause reflow?** visibility:hidden usually preserves layout; display:none changes layout.

**Why is transform often faster than left?** It can move an existing composited layer without recalculating normal layout.

**How do you fix forced reflow?** Separate reads and writes, reduce unnecessary measurements and verify with a trace.
