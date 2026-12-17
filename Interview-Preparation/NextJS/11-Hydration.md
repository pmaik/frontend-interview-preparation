# Hydration

**Interview priority: Very High**

## 1. Interview-ready overview

Hydration is the process where React attaches its client-side behavior to existing server-generated HTML. It makes the page interactive without normally recreating the entire DOM. The initial client render must match the server HTML.

## 2. Internal working

1.  Server generates HTML (at build time or request time).
2.  Browser parses and displays the HTML.
3.  JavaScript downloads, parses and executes.
4.  React associates the existing DOM with the client component tree and enables event handling.
5.  Effects run after the relevant commit. Later state updates follow normal React rendering.

In the App Router, Server Components themselves are not hydrated as client components; the RSC payload helps reconstruct the tree, while Client Components are hydrated. Suspense boundaries can allow selective hydration rather than waiting for the entire page.

## 3. Hydration mismatch

A mismatch occurs when the initial browser render differs from the server-generated HTML. React may warn and recover by client-rendering the affected content. Recovery can cost performance and should not be relied upon.

Common causes:

-   `Date.now()` or `Math.random()` during rendering.
-   Reading localStorage or window during initial rendering.
-   Different time zones or locale formatting.
-   Invalid HTML nesting, such as a div inside a paragraph.
-   Different initial data on the server and client.
-   Browser extensions modifying the HTML.

## 4. Example and fix

``` tsx
'use client';
import { useEffect, useState } from 'react';

export default function ThemeLabel() {
  const [theme, setTheme] = useState('light');
  useEffect(() => {
    setTheme(localStorage.getItem('theme') ?? 'light');
  }, []);
  return <span>{theme}</span>;
}
```

Both initial renders produce `light`. After hydration, the effect reads browser storage. This can cause a visible change; for a theme, reading a cookie on the server and passing a consistent initial value can be better.

## 5. Other approaches

-   Pass a stable timestamp or initial data from the server.
-   Use `useId` for stable React-generated IDs.
-   For a genuinely browser-only widget, use `next/dynamic` with `ssr: false` inside a Client Component. This sacrifices server-rendered content for that widget.
-   Use `suppressHydrationWarning` only for unavoidable differences on a specific element, not as a general fix. It is an escape hatch and works one level deep.

## 6. Rendering vs hydration

  Rendering                        Hydration
  -------------------------------- ---------------------------------
  Produces UI output               Connects React to existing HTML
  Can happen on server or client   Happens in browser
  Repeats on updates               Primarily initial attachment

## 7. Performance considerations

A page can appear visually complete before it becomes interactive. Large client bundles and expensive component initialization delay interactivity. Reduce client JavaScript, use Server Components, split expensive widgets and measure long tasks and INP. Do not assume SSR alone solves interaction latency.

## 8. Common interview questions

**Does CSR need hydration?** A purely client-rendered root normally uses `createRoot`, not hydration. Hydration is for existing server-rendered markup.

**Does SSG require hydration?** Interactive React components on a statically generated page still need hydration.

**Does useEffect run on the server?** No.

**What is selective hydration?** React can prioritize hydration of Suspense boundaries, including those a user interacts with, rather than treating the entire page as one blocking unit.

**How do you debug a mismatch?** Inspect the warning and component stack, compare server HTML with the initial client output, and remove nondeterministic values or browser-only reads from initial rendering.
