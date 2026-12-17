# Browser Rendering Process

## Overview
The browser converts HTML, CSS and JavaScript into pixels on the screen. It parses HTML into the DOM, parses CSS into the CSSOM, calculates styles and layout, paints visual elements and composites layers. JavaScript can change the DOM or styles and trigger additional rendering work. Understanding this pipeline helps us identify slow rendering and avoid unnecessary work.

## 1. From URL to document
When a user navigates to a URL, the browser may resolve DNS, establish a connection, negotiate TLS and send an HTTP request. Existing connections, caches and service workers can avoid some of these steps. The browser can begin parsing streamed HTML before the entire response arrives.

## 2. Rendering pipeline
```text
HTML -> DOM
CSS  -> CSSOM
DOM + CSSOM -> Style calculation / render tree
             -> Layout -> Paint -> Rasterization -> Composite
```

- **DOM:** Tree representing document nodes and their relationships.
- **CSSOM:** Representation of stylesheets and rules.
- **Style calculation:** Determines computed styles using the cascade, inheritance and selectors.
- **Layout:** Calculates sizes and positions of boxes.
- **Paint:** Records drawing instructions for text, backgrounds, borders and shadows.
- **Rasterization:** Converts drawing instructions into pixels or tiles.
- **Compositing:** Combines layers into the final frame.

The render tree is a useful conceptual model; real browser engines use more complex internal structures. Not every DOM node creates a layout box. For example, `display: none` removes an element from layout, while `visibility: hidden` generally preserves its space. Pseudo-elements may create boxes without corresponding DOM elements.

## 3. JavaScript and rendering
Ordinary synchronous scripts can block HTML parsing. Long JavaScript tasks also prevent the main thread from processing input and performing rendering work. The browser may skip rendering opportunities when busy.

```html
<script src="app.js" defer></script>
```
A deferred classic script downloads alongside parsing and executes after parsing, before DOMContentLoaded. Module scripts are deferred by default unless configured otherwise.

## 4. Rendering after updates
```js
element.style.width = '300px'; // may require layout and paint
 element.style.backgroundColor = 'red'; // generally paint
 element.style.transform = 'translateX(20px)'; // may be compositor-only
```
The exact work depends on the browser, affected elements and layer configuration. Browsers batch invalidations rather than immediately performing the entire pipeline for every assignment.

## 5. React and browser rendering
React's render phase calculates the desired UI. Its commit phase applies necessary DOM changes. The browser then performs its own rendering pipeline. A React re-render does not necessarily cause a DOM mutation, and a DOM mutation does not necessarily require every rendering stage.

## 6. Debugging practical scenario
For a slow analytics dashboard, record an interaction in Chrome DevTools Performance. Inspect long tasks, scripting, style recalculation, layout and paint. If JavaScript dominates, reduce computation or move suitable work to a worker. If layout dominates, inspect forced layout and DOM size. If paint dominates, inspect expensive visual effects and paint regions.

## Important Points to Remember
- Rendering is incremental; the browser does not rebuild everything on each update.
- The main thread handles much of scripting, style and layout; raster and compositor work may use other threads.
- At 60 Hz, a frame interval is about 16.7 ms, but available application time is smaller and refresh rates vary.
- requestAnimationFrame schedules work before a rendering opportunity, not after paint.

## Common Follow-up Questions
**DOM vs CSSOM?** DOM represents document structure; CSSOM represents stylesheet rules.

**Does every DOM update cause layout?** No. The affected properties and dependencies determine the work.

**What is the difference between paint and composite?** Paint describes visual drawing; compositing combines rasterized layers.

**Why does a long JS task cause jank?** It occupies the main thread and delays input processing and rendering.
