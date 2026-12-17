# React Performance Best Practices

## Overview
React performance optimization should be driven by user-visible problems and measurements. Optimize rendering, data fetching, bundle loading and browser work together rather than adding memoization everywhere.

## 1. A systematic approach
| Symptom | Investigate | Possible solution |
|---|---|---|
| Slow initial load | Network waterfall, bundle size, LCP | Route splitting, critical resources, caching |
| Typing lag | Long tasks, render cost, INP | State colocation, transitions, worker |
| Slow scrolling | DOM size, layout, paint | Virtualization, simpler row UI |
| Repeated requests | Request lifecycle, cache keys | Server-state caching, deduplication |
| Memory growth | Heap snapshots, retained objects | Cleanup listeners, timers, subscriptions |

## 2. State and rendering
Keep state close to its consumers. Derive values during render instead of syncing duplicate state with effects. Use immutable updates, stable keys and appropriately scoped context. Memoize expensive work only when dependencies are stable and measurement supports it.

## 3. Data-heavy dashboard scenario
For a dashboard with charts, filters and thousands of records:
- Use server-side filtering/aggregation when the dataset is large.
- Cache server data by query parameters; cancel obsolete requests or ignore stale responses.
- Debounce network search when appropriate, and use transitions or deferred values for expensive result rendering.
- Virtualize large tables; aggregate or downsample chart data when visually appropriate.
- Lazy-load optional charts and export features, not critical initial content.
- Profile React commits and browser long tasks under realistic data and device conditions.

## 4. Effects and cleanup
```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/reports?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then(r => { if (!r.ok) throw new Error('Request failed'); return r.json(); })
    .then(data => { if (!controller.signal.aborted) setRows(data); })
    .catch(error => { if (!controller.signal.aborted) setError(error); });
  return () => controller.abort();
}, [query]);
```
Cleanup prevents obsolete requests from updating the UI in this example. A server-state library can simplify caching, retries and request lifecycle. Clear timers and unsubscribe from external systems when no longer needed.

## 5. Interview scenario: How would you optimize a slow React application?
First reproduce the slow interaction and establish a baseline. Use browser DevTools to identify network, JavaScript, layout or paint bottlenecks, and React Profiler to inspect expensive component renders. Apply a targeted optimization, verify correctness and compare metrics under similar conditions. Avoid claiming improvements without measurement.

## Important Points to Remember
- Optimize perceived responsiveness, not just render counts.
- Avoid deep comparison or excessive memoization without evidence.
- Keep render pure; avoid expensive synchronous work in handlers.
- Test on slower devices and production-like builds.
- Track LCP, INP and CLS alongside application-specific interaction timings.

## Common Follow-up Questions
**What would you optimize first?** The measured bottleneck with the greatest user impact.

**How do you prove an improvement?** Compare repeatable before/after traces and user-facing metrics.

**When use a Web Worker?** For substantial CPU-bound computation that can run away from the DOM/main thread.

**How do you prevent unnecessary API calls?** Cache, deduplicate, debounce where appropriate and avoid unstable effect dependencies.
