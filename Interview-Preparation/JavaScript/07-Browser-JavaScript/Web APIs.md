# Web APIs

## Overview
Web APIs are browser-provided interfaces that extend JavaScript with capabilities such as networking, storage, DOM access and scheduling. They are not all part of the ECMAScript language.

| API | Use |
|---|---|
| IntersectionObserver | Observe visibility for lazy loading |
| ResizeObserver | Observe element size changes |
| MutationObserver | Observe DOM mutations |
| AbortController | Cancel supported asynchronous work |
| Performance API | Measure timing |
| URLSearchParams | Parse query parameters |
| Clipboard API | Clipboard access with security restrictions |

```js
const observer = new IntersectionObserver(entries => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      loadMore();
      observer.unobserve(entry.target);
    }
  }
});
observer.observe(sentinel);
// observer.disconnect() during cleanup
```
## Important Points
- APIs differ by runtime, browser support and security context.
- Some require permissions or user activation.
- Clean up observers, listeners and timers.
- Feature detection is preferable to browser-name detection.

## Follow-up Questions
**Is setTimeout part of ECMAScript?** No, it is provided by the host runtime.

**IntersectionObserver vs scroll listener?** Observer reports intersection changes without manually checking layout on every scroll event.
