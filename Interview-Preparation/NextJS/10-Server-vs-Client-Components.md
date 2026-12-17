# Server vs Client Components

**Interview priority: Very High**

## 1. Interview-ready overview

React Server Components execute on the server (at build time or request time). Their component implementation is not shipped as browser JavaScript. Client Components support state, effects, event handlers and browser APIs. In the Next.js App Router, components are Server Components by default unless they enter a client module boundary.

## 2. Comparison

  Feature                        Server Component   Client Component
  ------------------------------ ------------------ ---------------------------------
  useState / useEffect           No                 Yes
  Database access                Yes, on server     Through API
  Event handlers                 No                 Yes
  Browser APIs                   No                 Yes, after mount when necessary
  Component JS sent to browser   No                 Yes
  Initial HTML                   Can contribute     Can contribute

## 3. Practical example

``` tsx
// app/products/page.tsx (Server Component)
import AddToCart from './AddToCart';
import { getProducts } from '@/lib/db';

export default async function Page() {
  const products = await getProducts();
  return products.map(p => (
    <article key={p.id}>
      <h2>{p.name}</h2>
      <AddToCart id={p.id} />
    </article>
  ));
}
```

``` tsx
// app/products/AddToCart.tsx
'use client';
import { useState } from 'react';

export default function AddToCart({ id }: { id: string }) {
  const [added, setAdded] = useState(false);
  return <button onClick={() => setAdded(true)}>
    {added ? 'Added' : 'Add to cart'}
  </button>;
}
```

This example demonstrates local UI state, not a persisted cart. A real cart needs a mutation and error handling.

## 4. How it works internally

1.  React executes Server Components and produces the RSC payload, a representation of their rendered output with references to Client Components and their props.
2.  On the initial load, Next.js uses this payload and Client Components to produce HTML.
3.  The browser displays HTML, reconciles the tree using the RSC payload and hydrates Client Components.
4.  On subsequent App Router navigations, the browser can receive a new RSC payload rather than a full HTML document.

## 5. Composition and boundaries

`'use client'` marks a module boundary; its transitive imports become part of the client module graph. It does not mean every visually nested component must execute on the client. A Server Component can pass server-rendered content as `children` to a Client Component.

Props crossing the boundary must be serializable by React. Ordinary callback functions cannot cross it; Server Functions are a supported special case. Keep secrets and database modules server-only. Server rendering does not automatically make data safe: anything returned to the client may be visible.

## 6. Practical design decision

For an analytics dashboard, fetch initial authorized data on the server, and use Client Components for filters, charts, drag-and-drop and interactive tables. Keep the client boundary as small as practical. For frequent client-side refreshes, a query library may be useful.

## 7. Common interview questions

**Does `use client` disable SSR?** No. Client Components can be prerendered into HTML on the initial request and hydrated in the browser.

**Are Server Components the same as SSR?** No. SSR describes when HTML is generated; RSC describes where component code executes and what is sent to the client.

**Can a Server Component use context?** It cannot consume ordinary client React context. Place client providers around the subtree that needs them.

**Can a Client Component import a Server Component?** Not as a way to preserve its server execution. Compose it on the server and pass its output as children instead.

**Does a Server Component always run on every request?** No. Static rendering and caching may reuse its output.
