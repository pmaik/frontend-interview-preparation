# Bundle Size Optimization

## Overview
Bundle size optimization reduces the JavaScript and CSS that users need to download, parse and execute. Smaller initial bundles usually improve startup performance, especially on slow networks and low-end devices. The goal is not simply fewer bytes: it is less work on the critical path.

## 1. Understand the costs
- Download: affected by compressed transfer size and network speed.
- Parse and compile: affected by uncompressed code and device CPU.
- Execution: expensive initialization can block the main thread and hurt responsiveness.
- Caching: stable, content-hashed chunks can be reused across visits.

## 2. Analyze before optimizing
Use a Webpack bundle analyzer or a Rollup-compatible visualizer for Vite to identify large dependencies, duplicated packages and unexpectedly large chunks. Use Chrome Network to inspect transferred and decoded sizes, and Coverage to find code unused during the recorded interaction. Unused code in one recording is not necessarily dead code.

## 3. Code splitting
```jsx
import { lazy, Suspense } from 'react';
const Reports = lazy(() => import('./Reports'));
function ReportsPage() {
  return <Suspense fallback={<p>Loading...</p>}><Reports /></Suspense>;
}
```
Route-level splitting is usually a good starting point. Split heavy editors, chart libraries and rarely opened dialogs when useful. Avoid creating many tiny chunks that cause request waterfalls.

## 4. Reduce dependencies
Prefer targeted imports when the library supports them. Check actual production output rather than assuming a named import guarantees a smaller bundle.
```js
// Example: import only the needed Lodash method
import debounce from 'lodash/debounce';
```
Remove unused packages, check duplicate versions and replace heavy dependencies only when the maintenance and compatibility trade-offs make sense.

## 5. Build optimization
| Technique | Benefit |
|---|---|
| Tree shaking | Removes statically unused exports where safe |
| Minification | Removes unnecessary syntax and shortens code |
| Brotli or gzip | Reduces bytes transferred over the network |
| Content hashing | Enables long-lived caching of immutable assets |
| Code splitting | Defers downloading and executing noncritical code |

Webpack production mode enables common optimizations. Vite production builds also optimize and split code; exact configuration depends on the build version. Compression is typically configured on the server or CDN.

## 6. Practical dashboard scenario
For a dashboard with charts, reports and an admin editor, keep the shell and initial data view small. Load report routes and the editor on demand, reuse shared dependencies, and measure whether chart initialization is causing long tasks. Compare initial route transfer size, LCP and main-thread work before and after changes.

## Important Points to Remember
- Compression does not eliminate parsing or execution costs.
- A smaller bundle does not guarantee better INP if event handlers remain expensive.
- Avoid shipping development builds or unnecessary polyfills.
- Use bundle budgets in CI to detect regressions.

## Common Follow-up Questions
**Code splitting vs tree shaking?** Splitting changes when code loads; tree shaking removes code that is not needed.

**Should every component be lazy loaded?** No. Loading overhead and waterfalls can outweigh savings.

**How do you measure improvement?** Compare production builds, network transfer, CPU traces and real-user metrics under comparable conditions.
