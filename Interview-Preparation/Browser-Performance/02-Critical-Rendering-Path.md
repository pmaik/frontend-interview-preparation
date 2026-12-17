# Critical Rendering Path

## Overview
The critical rendering path is the sequence of work required to turn initial resources into visible content. It includes fetching and parsing HTML, discovering critical CSS and scripts, calculating styles, layout and painting. Optimization means reducing critical resources, their size and dependency chains so useful content appears sooner.

## 1. Critical resources and dependencies
```text
HTML -> discover stylesheet -> download CSS -> style/layout -> paint
     -> discover blocking script -> download/execute -> continue parsing
```
CSS is normally render-blocking when applicable to the current media. It does not generally block HTML parsing directly, but a parser-blocking script may wait for earlier blocking stylesheets because it can query computed styles. The preload scanner can discover resources ahead of the main parser.

## 2. Script loading strategies
| Script | Download | Execution |
|---|---|---|
| Classic without attributes | Can block parser | When available, before parsing continues |
| async | Parallel with parsing | As soon as ready; order not guaranteed |
| defer | Parallel with parsing | After parsing, in document order |
| type=module | Module graph fetched | Deferred by default |

```html
<script src="analytics.js" async></script>
<script src="app.js" defer></script>
<script type="module" src="main.js"></script>
```
Use async for independent scripts and defer for scripts that need the parsed DOM or predictable order. Async execution can still interrupt parsing and occupy the main thread.

## 3. CSS optimization
Keep critical above-the-fold styles small. Remove unused CSS, avoid long chains of CSS imports and load noncritical styles appropriately. Inlining a small amount of critical CSS can remove a network dependency, but excessive inline CSS increases HTML size and reduces reuse through caching.

```html
<link rel="stylesheet" href="/main.css">
<link rel="stylesheet" href="/print.css" media="print">
```
The print stylesheet normally does not block screen rendering.

## 4. Resource discovery and priority
```html
<link rel="preload" as="image" href="/hero.webp">
<link rel="preconnect" href="https://fonts.example.com" crossorigin>
<img src="/hero.webp" fetchpriority="high" width="1200" height="600" alt="Dashboard preview">
```
Preload helps when an important resource is discovered late. Preconnect prepares a connection to a critical origin. Use these selectively: prioritizing everything defeats prioritization and can waste bandwidth. Match preload attributes to the eventual request to avoid duplicate downloads.

## 5. Practical optimization workflow
For a slow landing page, inspect the Network waterfall and LCP breakdown. Check whether the hero image is discovered only after JavaScript executes, whether CSS blocks rendering, and whether a large bundle delays main-thread work. Make critical content available in HTML where possible, reduce blocking CSS, split noncritical JavaScript and prioritize the actual LCP resource.

SSR can improve early content discovery, but expensive server rendering or hydration can still hurt performance. Measure rather than assume SSR is always faster.

## Important Points to Remember
- Critical resources differ by page and viewport.
- DOMContentLoaded is not a visual performance metric; it waits for deferred scripts, not all images.
- The load event waits for many dependent resources but not all possible future work or lazy-loaded resources.
- A fast network does not guarantee fast rendering if JavaScript is expensive.

## Common Follow-up Questions
**Is CSS parser-blocking?** Normally no, but it can indirectly delay parser-blocking scripts.

**async vs defer?** Both download without blocking parsing; async executes when ready, defer after parsing in order.

**Does preload execute JavaScript?** No, it fetches a resource for later use.

**How do you identify a critical request chain?** Inspect the network waterfall, initiators and performance trace to find dependencies delaying visible content.
