# Core Web Vitals

## Overview
Core Web Vitals are user experience metrics that measure loading, responsiveness and visual stability. LCP measures when the largest eligible visible content is rendered, INP measures interaction responsiveness across a visit, and CLS measures unexpected layout shifts. They should be evaluated using real-user data as well as controlled lab tests.

## 1. Thresholds
| Metric | Good | Needs improvement | Poor |
|---|---|---|---|
| LCP | <= 2.5 s | > 2.5 to 4 s | > 4 s |
| INP | <= 200 ms | > 200 to 500 ms | > 500 ms |
| CLS | <= 0.1 | > 0.1 to 0.25 | > 0.25 |

Evaluate each metric at the 75th percentile of page visits, typically segmented by mobile and desktop. CLS is unitless. INP replaced FID as a Core Web Vital in 2024.

## 2. Largest Contentful Paint (LCP)
LCP measures the render time of the largest eligible image or text block visible in the viewport, relative to navigation. Candidates can change as content loads. It is not the time when the whole page finishes loading.

For an image LCP, investigate four parts: TTFB, resource load delay, resource load duration and element render delay.

```html
<img src="hero.webp" width="1200" height="600"
     fetchpriority="high" alt="Product overview">
```
Improve server response, discover the hero early, use efficient image sizes, avoid lazy-loading the LCP image and reduce render-blocking resources. If the image downloads quickly but renders late, investigate CSS and JavaScript rather than just compression.

## 3. Interaction to Next Paint (INP)
INP observes qualifying click, tap and keyboard interactions throughout the visit and reports a near-worst interaction latency, with outlier handling for pages with many interactions. It includes input delay, event processing and presentation delay. Scrolling and hovering alone are not qualifying interactions.

For a slow dashboard filter, reduce expensive synchronous computations, virtualize large lists, split long tasks, avoid unnecessary React renders and consider Web Workers for CPU-heavy work. React transitions can help prioritize urgent updates but do not make arbitrary synchronous computation interruptible.

## 4. Cumulative Layout Shift (CLS)
CLS measures unexpected movement using impact fraction multiplied by distance fraction. It reports the largest session window of shifts (up to five seconds, with less than one second between shifts). Certain shifts within 500 ms of qualifying user input are excluded.

```html
<img src="photo.webp" width="640" height="360" alt="Preview">
```
Reserve space for images, ads and async content. Avoid inserting content above existing content unexpectedly. Use compatible font fallbacks and stable skeleton dimensions.

## 5. Measuring performance
```js
import { onLCP, onINP, onCLS } from 'web-vitals';
onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```
In production send metrics to an analytics endpoint with appropriate privacy controls. Segment by route, device and release. PageSpeed Insights can show CrUX field data where available; Lighthouse provides lab diagnostics. Total Blocking Time is a useful lab diagnostic, not a replacement for real INP.

## 6. Practical interview scenario
If LCP is 4.5 seconds, INP is 350 ms and CLS is 0.03, loading is poor, responsiveness needs improvement and visual stability is good. Inspect LCP phases and interaction traces separately; do not optimize CLS just because it is another metric. Measure again after targeted changes.

## Important Points to Remember
- FCP, TTFB and TBT are useful diagnostics but not the three Core Web Vitals.
- A single Lighthouse run cannot represent all real users.
- Optimizing one metric can hurt another; validate all three.

## Common Follow-up Questions
**FID vs INP?** FID measured only input delay for the first interaction; INP considers interaction latency across the visit.

**Can a page have good LCP but poor INP?** Yes, initial content may appear quickly while interactions remain expensive.

**Why use the 75th percentile?** It represents a broad majority of visits rather than just the average experience.
