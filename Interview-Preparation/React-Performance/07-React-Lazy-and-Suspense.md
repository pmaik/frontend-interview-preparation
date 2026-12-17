# React.lazy and Suspense

## Overview
React.lazy delays loading a component's module until React attempts to render it. Suspense displays fallback UI when a descendant suspends. Together they enable component-level code splitting.

## 1. Basic usage
```jsx
const Settings = lazy(() => import('./Settings'));
function Page() {
  return <Suspense fallback={<SettingsSkeleton />}><Settings /></Suspense>;
}
```
Declare lazy components at module scope. React caches the loader promise and resolved component. The imported module must provide a default component export, or adapt a named export:
```jsx
const Chart = lazy(() => import('./charts').then(m => ({ default: m.Chart })));
```

## 2. Loading and errors
```jsx
<ErrorBoundary>
  <Suspense fallback={<Spinner />}><Chart /></Suspense>
</ErrorBoundary>
```
Suspense handles pending work; an error boundary handles rejected lazy imports. Simply remounting a boundary may not retry a cached rejected loader; design a suitable retry or reload strategy.

## 3. Boundary placement
A single boundary can replace a large region with a fallback. Nested boundaries allow independent sections to reveal progressively. Keep already useful UI visible where possible; transitions can prevent already revealed content from being replaced by a fallback during non-urgent updates.

## Important Points to Remember
- Suspense does not automatically detect fetch calls in useEffect.
- Suspense-enabled frameworks and reading supported promises with use can integrate data loading.
- Initial suspended renders do not preserve unmounted component state.
- Streaming SSR can use Suspense boundaries to progressively deliver HTML.

## Common Follow-up Questions
**lazy vs import()?** import loads a module; lazy integrates a component loader with React rendering.

**Can Suspense catch errors?** Use an error boundary for errors.

**Why declare lazy outside render?** To preserve component identity and avoid state resets.
