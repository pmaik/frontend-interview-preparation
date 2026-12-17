# React Profiler

## Overview
React Profiler helps identify which components render, how expensive committed rendering is and whether optimizations reduce work. Use React DevTools Profiler for interactive investigation and the Profiler component for programmatic measurements.

## 1. DevTools workflow
Open React DevTools Profiler, record a representative interaction, stop recording, inspect commits and flame/ranked views. Where supported, enable recording of why components rendered. Compare the same interaction before and after optimization.

## 2. Programmatic profiling
```jsx
function onRender(id, phase, actualDuration, baseDuration, startTime, commitTime) {
  console.log({ id, phase, actualDuration, baseDuration, startTime, commitTime });
}
<Profiler id="Reports" onRender={onRender}>
  <Reports />
</Profiler>
```
| Metric | Meaning |
|---|---|
| actualDuration | Time spent rendering the profiled subtree for this update |
| baseDuration | Estimated cost of rendering the whole subtree without optimizations |
| phase | mount, update or nested-update |
| commitTime | Timestamp shared by profilers in the same commit |

## 3. Practical scenario
If a dashboard chart renders on every keystroke, inspect props and context changes. Colocate input state or stabilize chart props, then record again. Check browser Performance traces as well: layout, paint, network and event-handler work may be the real bottleneck.

## Important Points to Remember
- Development Strict Mode and profiling overhead can distort absolute timings.
- Production profiling requires an appropriate profiling-enabled build.
- React Profiler does not measure all browser work or user-perceived latency.
- Avoid drawing conclusions from a single noisy recording.

## Common Follow-up Questions
**actualDuration vs baseDuration?** Actual is measured render work; base estimates full subtree render cost.

**Does a large render count prove poor performance?** No, cost and interaction latency matter.

**React Profiler vs Chrome Performance?** React focuses on component rendering; Chrome traces broader browser and main-thread activity.
