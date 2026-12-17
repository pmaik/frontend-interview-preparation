# Chrome DevTools Performance

## Overview
Chrome DevTools helps identify whether a slow application is limited by network requests, JavaScript execution, rendering, layout or memory. Measure first, identify the bottleneck, make a targeted change and measure again.

## 1. Network panel
- Inspect waterfall, initiator, priority, transfer size and Timing.
- Use throttling to simulate slower connections.
- Disable cache for cold-load tests while DevTools is open; also test warm loads.
- Check duplicate requests, late resource discovery and cache headers.

## 2. Performance panel
Record a page load or a slow interaction, then stop recording. Inspect the main-thread flame chart, network activity, screenshots and rendering events. A long task exceeds 50 ms; its blocking portion can delay input processing.

Use Bottom-up to identify expensive aggregated work and Call tree to understand call relationships. Inspect self time versus total time: self time excludes child calls, total time includes them.

## 3. Layout and paint debugging
Look for repeated Layout events after JavaScript DOM writes and geometry reads. Enable paint flashing in the Rendering tools to identify repainted regions. Compositor layers can help animations, but too many layers increase memory costs.

```js
// Avoid alternating reads and writes
const widths = elements.map(el => el.offsetWidth);
elements.forEach((el, i) => {
  el.style.width = `${widths[i] + 10}px`;
});
```
Batching reads before writes can reduce forced layouts.

## 4. Memory panel
Use heap snapshots to inspect retained objects and detached DOM nodes. Compare snapshots after repeating an interaction and allowing garbage collection. Allocation instrumentation helps locate allocation sites. A rising heap alone does not prove a leak; look for objects that remain reachable unexpectedly.

## 5. Coverage and React Profiler
Coverage shows JavaScript and CSS unused during the recording, useful for identifying splitting opportunities. React DevTools Profiler identifies expensive component commits and render durations. Browser Performance traces additionally show layout, paint and non-React work.

## 6. Practical scenario: slow analytics dashboard
1. Reproduce a slow filter interaction with representative data.
2. Record a trace and identify whether network, scripting or layout dominates.
3. If scripting dominates, inspect filtering, chart processing and React renders.
4. Optimize the measured bottleneck: memoize expensive calculations, virtualize rows or move suitable CPU work to a worker.
5. Repeat the same test and compare interaction latency and main-thread duration.

## Important Points to Remember
- Use production builds for realistic measurements.
- Development Strict Mode can add extra React work.
- CPU throttling is an approximation, not an exact real-device simulation.
- Profiling itself adds overhead; compare equivalent recordings.

## Common Follow-up Questions
**How do you identify a long task?** Inspect main-thread tasks in the Performance trace and their call stacks.

**React Profiler vs Performance panel?** React Profiler focuses on component rendering; Performance covers the broader browser pipeline.

**How do you confirm a memory leak?** Reproduce repeated usage, compare retained objects and inspect retaining paths after collection.
