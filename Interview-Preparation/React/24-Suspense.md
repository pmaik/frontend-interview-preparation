# Suspense

## Overview
Suspense lets React display a fallback while a descendant is waiting for a supported resource, such as a lazy-loaded component or a promise read using React 19's use API. React retries rendering when the resource becomes ready.

## 1. Lazy-loaded component
```jsx
const Reports = lazy(() => import('./Reports'));
function App() {
  return <Suspense fallback={<p>Loading reports...</p>}><Reports /></Suspense>;
}
```
Declare lazy components outside other components. The imported module should provide a default export, or adapt the promise to return one.

## 2. Reading a promise in React 19
```jsx
function User({ userPromise }) {
  const user = use(userPromise);
  return <h2>{user.name}</h2>;
}
```
A pending promise suspends rendering; a fulfilled promise provides its value; a rejected promise is handled by an error boundary. Use a stable promise from a framework, cache or server component rather than creating a fresh uncached promise every render.

## 3. Nested boundaries
```jsx
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<TableSkeleton />}><Table /></Suspense>
</Suspense>
```
Nested boundaries let independent sections reveal progressively. Choose boundaries based on the desired loading experience, not every individual component.

## 4. Already visible content
If visible content suspends again, React may show the fallback. A transition or deferred value can help keep existing content visible while preparing the next view. If React hides visible content, it cleans up layout effects and reruns them when content is revealed.

## 5. Server rendering
Suspense integrates with streaming server rendering and selective hydration in supported frameworks. It allows parts of the page to be sent and hydrated independently instead of waiting for every resource.

## Important Points to Remember
- Fetching inside useEffect does not automatically activate Suspense.
- Suspense is not a general-purpose error handler or request cache.
- React does not preserve state for a tree that suspends before its first successful mount.
- Pair Suspense with an error boundary for failed lazy imports or rejected resources.

## Common Follow-up Questions
**Does Suspense replace loading state for all APIs?** No, only supported suspending sources.

**Can Suspense boundaries be nested?** Yes, to control reveal behavior.

**What is the difference between lazy and Suspense?** lazy defers loading a component; Suspense provides the fallback while it is pending.
