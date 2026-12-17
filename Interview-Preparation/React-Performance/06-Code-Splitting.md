# Code Splitting

## Overview
Code splitting divides JavaScript into smaller chunks that can be loaded when needed. It reduces initial download, parsing and execution costs, especially for large applications with many routes or optional features.

## 1. Dynamic imports
```js
async function exportReport(rows) {
  const { exportCSV } = await import('./exportCSV.js');
  exportCSV(rows);
}
```
A bundler can create a separate chunk for this module. import() returns a promise resolving to a module namespace. Static imports generally participate in the initial dependency graph, subject to bundler optimization.

## 2. Route and component splitting
```jsx
const Reports = lazy(() => import('./Reports'));
function App() {
  return <Suspense fallback={<p>Loading reports...</p>}><Reports /></Suspense>;
}
```
Route-level splitting is often the best starting point. Split heavy editors, charts or export features that are not needed immediately. Frameworks such as Next.js provide their own route splitting and dynamic-loading facilities.

## 3. Code splitting vs tree shaking
| Code splitting | Tree shaking |
|---|---|
| Changes when code is loaded | Removes unused code when safe |
| Creates chunks | Reduces shipped code |
| May introduce additional requests | Depends on static analysis and side effects |

## 4. Trade-offs and measurement
Too many tiny chunks can introduce request overhead and waterfalls. Avoid splitting critical above-the-fold code unnecessarily. Prefetch likely next routes when appropriate, but avoid wasting bandwidth. Use bundle analyzers, Network and Performance panels to inspect chunk size, request timing and main-thread execution.

## Important Points to Remember
- Code splitting does not automatically reduce total code downloaded across a complete session.
- Handle failed chunk loads with an error boundary and recovery strategy.
- Use content-hashed assets and deployment strategies that avoid stale chunk references.
- Dynamic imports with arbitrary paths may limit bundler analysis.

## Common Follow-up Questions
**Does dynamic import always create a separate chunk?** It depends on bundler configuration and dependency graph.

**Where would you split a dashboard?** Routes, optional charts, export modules and rarely used dialogs.

**Does splitting improve LCP automatically?** No; it helps if initial JavaScript is a bottleneck and does not delay critical content.
