# Browser Performance Best Practices

## Overview
Browser performance optimization is a measurement-driven process. Improve the critical loading path, reduce main-thread work, avoid unnecessary rendering and use caching effectively. Prioritize changes according to user impact rather than applying every optimization blindly.

## 1. Loading performance
- Keep initial JavaScript small using route splitting and tree shaking.
- Deliver compressed assets through a CDN where appropriate.
- Prioritize the LCP resource; avoid lazy-loading it.
- Defer noncritical scripts and use resource hints selectively.
- Cache hashed assets for long periods and revalidate HTML appropriately.

## 2. Runtime responsiveness
- Break long CPU tasks into smaller work units where possible.
- Move suitable computation to Web Workers; account for message-transfer overhead.
- Virtualize large tables and lists.
- Debounce search requests and throttle high-frequency events where appropriate.
- Avoid layout thrashing by grouping DOM reads and writes.
- Prefer transform and opacity for animations when they can be composited efficiently.

## 3. Visual stability
Reserve dimensions for images, charts and embeds. Avoid inserting unexpected content above the current viewport. Choose font loading strategies that balance text visibility and layout stability.

## 4. Scenario: slow data-heavy dashboard
Suppose a dashboard has a large initial bundle, 50,000 table rows and interactive charts.

First measure production performance using Network, Performance and React Profiler. If initial JS dominates startup, split report routes and inspect heavy libraries. If the table causes expensive rendering, use server pagination or virtualization depending on requirements. If chart calculations block input, optimize algorithms or move suitable work to a worker. Cache API data and cancel obsolete requests when filters change. Reserve space for charts to avoid layout shifts.

Measure LCP, interaction latency, main-thread work and memory again under comparable conditions. Validate with field data rather than claiming improvements from implementation alone.

## 5. Optimization decision table
| Symptom | Investigate | Possible fix |
|---|---|---|
| Slow initial load | Waterfall, LCP breakdown | Critical resource priority, smaller bundles |
| Slow typing | Long tasks, component renders | Reduce work, defer expensive rendering |
| Janky scroll | Layout, paint, DOM size | Virtualization, efficient event handlers |
| Layout jumps | Layout shift records | Reserve dimensions |
| Repeated downloads | Cache headers | Versioned assets and cache policy |
| Growing memory | Retained objects | Cleanup listeners, timers and caches |

## 6. Interview-ready answer: How would you optimize a slow frontend?
I would first reproduce the issue and measure it using Chrome DevTools, Lighthouse and React Profiler where relevant. I would identify whether the bottleneck is network, JavaScript, rendering or memory. Then I would apply targeted optimizations, such as code splitting, caching, virtualization or reducing expensive main-thread work. Finally, I would compare before-and-after metrics and monitor real-user performance to ensure the improvement is meaningful.

## Important Points to Remember
- Optimize measured bottlenecks, not assumptions.
- SSR can improve initial content delivery but hydration still has a cost.
- Memoization, caching and preloading all have trade-offs.
- Performance budgets and monitoring prevent regressions.

## Common Follow-up Questions
**What would you optimize first?** The bottleneck with the largest measured user impact.

**How do you prevent regressions?** Bundle budgets, CI audits, representative interaction tests and real-user monitoring.

**Is performance only about page load?** No. Responsiveness, visual stability, memory and smooth interactions also matter.
