# Lazy Loading

## Overview
Lazy loading delays fetching or initializing noncritical resources until they are needed. It reduces initial network and execution work, improving initial loading when used correctly. It can also introduce delays later, so critical content should generally load eagerly.

## 1. Images and iframes
```html
<img src="gallery.webp" loading="lazy" width="640" height="480" alt="Gallery">
<iframe src="/embedded-report" loading="lazy" title="Report"></iframe>
```
Native lazy loading uses browser heuristics to fetch resources near the viewport, not necessarily only when visible. Reserve dimensions to avoid layout shifts. Do not lazy-load the main LCP image.

## 2. JavaScript and React
```jsx
const Reports = React.lazy(() => import('./Reports'));
function Page() {
  return <Suspense fallback={<p>Loading reports...</p>}><Reports /></Suspense>;
}
```
Code splitting creates separate chunks; lazy loading decides when to fetch or render them. Add an error boundary for failed chunk loading. Declare lazy components outside render.

## 3. IntersectionObserver
```js
const observer = new IntersectionObserver(entries => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      loadSection(entry.target);
      observer.unobserve(entry.target);
    }
  }
}, { rootMargin: '200px' });
observer.observe(section);
// observer.disconnect() during cleanup
```
Useful for infinite scrolling, deferred widgets and custom visibility-based behavior. Handle request failures and duplicate loads.

## Important Points to Remember
- Lazy loading is different from virtualization: virtualization limits mounted DOM nodes.
- Avoid excessive splitting that creates request waterfalls.
- Use meaningful placeholders and measure interaction delays.

## Common Follow-up Questions
**Lazy loading vs eager loading?** Eager loads immediately; lazy delays until needed.

**Does React.lazy lazy-load images?** No, it loads component modules.

**When should you avoid lazy loading?** For critical above-the-fold content and resources needed immediately.
