# CSR — Client-Side Rendering

## 1. Interview-ready overview
CSR means generating or updating page content in the browser using JavaScript. In a traditional CSR application, the server returns a minimal HTML shell, the browser downloads JavaScript, fetches data and renders the UI. It is useful for highly interactive applications where initial public content and SEO are less important.

## 2. Internal working
```text
Browser requests page
  -> HTML shell arrives
  -> JavaScript downloads, parses and executes
  -> Client fetches data
  -> React renders content
  -> Browser paints UI
```
These steps can overlap depending on resource loading and application design. Large bundles and sequential API requests can delay meaningful content.

## 3. Next.js example
```tsx
'use client';
import { useEffect, useState } from 'react';

type Product = { id: number; title: string };
export default function Products() {
  const [items, setItems] = useState<Product[] | null>(null);
  const [error, setError] = useState(false);
  useEffect(() => {
    const controller = new AbortController();
    fetch('/api/products', { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error('Request failed');
        return res.json();
      })
      .then(setItems)
      .catch(err => {
        if (err.name !== 'AbortError') setError(true);
      });
    return () => controller.abort();
  }, []);
  if (error) return <p>Could not load products</p>;
  if (!items) return <p>Loading...</p>;
  return <ul>{items.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```
The product data is fetched in the browser after mount. The initial HTML may still contain the loading UI because Next.js can pre-render Client Components. `use client` does not mean SSR is disabled.

## 4. Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Rich interactions | Initial content depends on JS and data |
| Client-side navigation | More browser CPU work |
| Can use static hosting for suitable apps | SEO can be harder for client-only content |
| Flexible client state | Loading and error handling required |

## 5. When to use
Authenticated admin dashboards, interactive editors, filters and user-specific widgets. For an analytics dashboard, initial shell or summary can be server-rendered while filters and charts fetch updates on the client. TanStack Query or RTK Query can handle caching, deduplication and refetching better than repeated manual effects.

## 6. Optimization
Split large bundles, avoid request waterfalls, cache server state, use loading skeletons and virtualize large lists. Never expose private API credentials in client code. Client-side authorization checks do not replace server authorization.

## 7. Follow-up questions
**Is CSR bad for SEO?** Not always, but crawlers may have difficulty with delayed JavaScript content. Server-generated public content is generally more reliable.

**Is CSR the same as SPA?** No. SPA describes navigation architecture; CSR describes where content is rendered.

**Can SSR and CSR coexist?** Yes. Server-render initial content and use client rendering for subsequent interactions.

**Does useEffect run on the server?** No, effects run on the client after commit.

