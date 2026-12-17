# Frontend Performance Architecture

## Overview

Performance architecture is the set of design decisions that keep the application fast as features and data grow. Start with measurable budgets, not blanket memoization.

## Design workflow

1. Measure real-user p75 LCP, INP and CLS by route and device. Good thresholds are LCP <= 2.5s, INP <= 200ms and CLS <= 0.1.
2. Use DevTools to isolate network, JavaScript, rendering or backend bottlenecks.
3. Set route-level compressed JS budgets and API response targets based on baseline measurements.
4. Prioritize critical resources, parallelize independent requests, split noncritical code and avoid unnecessary client work.
5. Add CI regression checks and real-user monitoring after release.

## Example: monitoring dashboard

Load the shell and summary first, then independently load chart widgets. Request server-aggregated time series at a granularity appropriate to the viewport. Batch incoming live updates at a reasonable frequency rather than rendering every event. Use virtualization for logs and bounded caches to avoid memory growth.

```tsx
const Chart = React.lazy(() => import('./Chart'));
function Panel() {
  return <React.Suspense fallback={<div style={{height: 240}}>Loading chart...</div>}>
    <Chart />
  </React.Suspense>;
}
```

The fixed-height fallback helps reserve space. Add an error boundary for failed chunk loading. Lazy loading is not useful for every component: too many small chunks can increase waterfalls.

| Bottleneck | Architecture response |
|---|---|
| Slow initial load | CDN, critical resources, route splitting |
| Slow interaction | Reduce long tasks, defer nonurgent rendering |
| Huge data | Aggregation, pagination, virtualization |
| Repeated requests | Query deduplication, cache policy |
| Memory growth | Cleanup subscriptions, bound caches |

## Interview follow-ups

**How do you optimize a slow dashboard?** Measure first, identify the expensive stage, change one bottleneck and compare before/after metrics.

**Why not memoize everything?** Comparisons and retained values have costs. Profile expensive renders and stabilize props where useful.

**How do you prevent regressions?** Bundle budgets, representative lab tests and production field metrics segmented by release.
