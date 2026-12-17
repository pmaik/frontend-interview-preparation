# SSR — Server-Side Rendering

## 1. Interview-ready overview
SSR generates HTML on the server for an incoming request. The browser receives meaningful HTML and React hydrates interactive Client Components. Request-time SSR is useful when initial content depends on fresh or request-specific data.

## 2. Internal working
```text
Request -> Server fetches data -> Server renders HTML
        -> Browser displays HTML -> JS loads -> Hydration
```
With streaming, parts of the response may arrive before all data is ready. In App Router, the React Server Component payload also supports rendering and navigation.

## 3. Pages Router example
```tsx
export async function getServerSideProps() {
  const res = await fetch('https://api.example.com/products');
  if (!res.ok) throw new Error('Fetch failed');
  return { props: { products: await res.json() } };
}
export default function Products({ products }) {
  return <ul>{products.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```
getServerSideProps runs on the server for requests, not at build time. Returned props are serialized for the browser, so never include secrets.

## 4. App Router example
```tsx
// app/products/page.tsx
export default async function Products() {
  const res = await fetch('https://api.example.com/products', {
    cache: 'no-store',
  });
  if (!res.ok) throw new Error('Fetch failed');
  const products = await res.json();
  return <ul>{products.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```
This illustrates uncached request-time fetching in the conventional App Router model. Caching defaults and route configuration vary by Next.js version and Cache Components configuration. Do not assume every async Server Component is SSR.

## 5. Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Meaningful initial HTML | Server work per request |
| Fresh/request-specific data | Slow upstream APIs can increase TTFB |
| Better crawlability | Hydration can still delay interaction |
| Server-side access to private services | More infrastructure than static hosting |

## 6. Use cases and trade-offs
Personalized pages, request-specific pricing, frequently changing public content. A private dashboard may benefit from SSR for initial data but does not need SSR for SEO. Public product descriptions may be static while stock is fetched dynamically.

Optimize by parallelizing independent requests, caching safe shared data, streaming slow sections and reducing client JS. Never publicly cache personalized responses without correct isolation.

## 7. Follow-up questions
**Does SSR improve performance automatically?** No. It can improve initial content visibility but slow server work increases TTFB.

**SSR vs Server Components?** SSR produces HTML on the server; Server Components describe where component code executes. Client Components can also be pre-rendered on the server.

**Does SSR eliminate JavaScript?** No. Interactive Client Components still require JavaScript and hydration.

**Can SSR responses be cached?** Yes, when safe and explicitly configured; personalized data requires special care.

