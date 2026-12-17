# Dynamic Imports and Tree Shaking

## Overview
Dynamic import allows us to load a JavaScript module when it is needed instead of including it in the initial loading path. Tree shaking removes unused code from the production bundle when the bundler can prove it is safe to remove.

Both improve frontend performance, but solve different problems. Dynamic imports help control when code is loaded, while tree shaking reduces how much unnecessary code is shipped.

## 1. Static vs dynamic import
```js
import { formatDate } from './utils.js';
```
Static imports declare dependencies before module evaluation.

```js
async function handleClick() {
  const { formatDate } = await import('./utils.js');
  console.log(formatDate(new Date()));
}
```
`import()` returns a Promise that resolves to a module namespace object after loading and evaluation. It rejects if loading, linking or evaluation fails.

For default exports:
```js
const { default: Chart } = await import('./Chart.js');
```

## 2. How code splitting works
Bundlers such as webpack, Rollup and tools built on them can recognize dynamic import boundaries and generate separate chunks.

Conceptual example:
```text
Initial bundle
  App + navigation
       |
       | User opens reports
       v
Reports chunk + chart dependencies
```
The initial page does not need to download every feature immediately. The bundler may extract shared dependencies into separate chunks. A dynamic import does not guarantee exactly one separate chunk.

### Error handling
```js
async function openReport() {
  try {
    const { renderReport } = await import('./report.js');
    renderReport();
  } catch (error) {
    console.error('Unable to load report', error);
  }
}
```
Network failures and stale chunk URLs after deployments are practical production concerns.

## 3. React.lazy and Suspense
```jsx
import { lazy, Suspense } from 'react';

const Reports = lazy(() => import('./Reports.jsx'));

export default function App() {
  return (
    <Suspense fallback={<p>Loading reports...</p>}>
      <Reports />
    </Suspense>
  );
}
```
React.lazy expects a Promise resolving to an object whose default property is a component. Suspense displays fallback UI while the component is loading. A rejected lazy import should be handled by an Error Boundary.

For named exports:
```jsx
const Reports = lazy(() =>
  import('./Reports.jsx').then(module => ({
    default: module.Reports
  }))
);
```
Declare lazy components outside render to preserve component identity.

## 4. Next.js dynamic imports
```jsx
import dynamic from 'next/dynamic';

const Chart = dynamic(() => import('./Chart'), {
  loading: () => <p>Loading chart...</p>
});
```
In a Client Component, `{ ssr: false }` can disable server rendering for a dynamically loaded component that requires browser-only APIs. It is not supported as an option in Server Components. Avoid disabling SSR unnecessarily.

## 5. What is tree shaking?
Suppose a utility module exports three functions:
```js
// utils.js
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
export const multiply = (a, b) => a * b;

// app.js
import { add } from './utils.js';
console.log(add(2, 3));
```
A production bundler can potentially remove subtract and multiply because they are unused and have no required side effects.

### How does it work?
1. Analyze the module dependency graph.
2. Identify exports and statements that are reachable or used.
3. Preserve code needed for observable behavior.
4. Eliminate unused safe code during optimization.

Static ESM syntax makes this analysis easier. Minification and tree shaking are related but distinct: minification reduces representation size; tree shaking eliminates unnecessary code.

## 6. Side effects and tree shaking
```js
// analytics.js
console.log('Analytics initialized');
export function track() {}
```
Even if track is unused, the top-level console.log is an observable side effect that may need to be preserved when the module is imported.

A package may declare:
```json
{
  "sideEffects": ["**/*.css", "./src/polyfills.js"]
}
```
This informs compatible bundlers that other files can be treated as side-effect-free at module level. Setting `sideEffects: false` incorrectly may remove CSS, registrations or polyfills that the application needs.

## 7. Comparison
| Concept | Purpose | Example |
|---|---|---|
| Dynamic import | Load code asynchronously | import('./Chart') |
| Code splitting | Divide output into chunks | Route-level chunks |
| Lazy loading | Delay loading until needed | React.lazy |
| Tree shaking | Remove unused code | Unused ESM exports |
| Minification | Reduce code representation size | Shortened identifiers |

## 8. Practical performance strategy
- Split large routes, editors, charts and rarely used dialogs.
- Keep essential above-the-fold code readily available.
- Avoid creating many tiny chunks that introduce unnecessary network overhead.
- Consider preloading likely next routes to avoid waterfalls.
- Use a bundle analyzer to verify actual production output.
- Measure loading performance, not just bundle size.

Dynamic loading may improve initial download and JavaScript execution costs, but it can delay the first interaction with a feature. Tree shaking can reduce download, parse and execution work.

## Important Points to Remember
- import() returns a Promise, not the exported function directly.
- Modules are normally cached after loading.
- Named imports alone do not guarantee tree shaking.
- CommonJS can sometimes be optimized, but dynamic exports make analysis harder.
- Arbitrary dynamic import paths may cause bundler errors or broad context bundles.
- Suspense loading fallback is not an error handler.

## Common Follow-up Questions
**Does dynamic import remove unused code?** No. It controls loading; tree shaking removes unused code.

**Can dynamic imports improve LCP?** Potentially, if they reduce critical-path JavaScript. Delaying critical content can instead worsen LCP.

**Why does tree shaking sometimes fail?** Side effects, dynamic access, CommonJS dependencies or build configuration can prevent safe elimination.

**Is tree shaking performed by the browser?** Typically no. Production bundlers perform it at build time.

**What happens if a lazy chunk fails to load?** The import rejects. Provide error handling and an appropriate retry or reload strategy.

**What is the difference between lazy loading and code splitting?** Code splitting creates separate output chunks; lazy loading decides when to request them.
