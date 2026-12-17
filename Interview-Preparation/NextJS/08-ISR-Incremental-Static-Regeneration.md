# ISR — Incremental Static Regeneration

## 1. Interview-ready overview
ISR allows Next.js to regenerate cached static pages after deployment without rebuilding the entire website. It combines fast static delivery with periodic or on-demand content updates. It is useful when content can tolerate a small amount of staleness.

## 2. Internal working
Suppose a page is generated with a revalidation interval of 60 seconds.
```text
Initial generation -> Cached page served
After 60 seconds -> Next eligible request receives stale page
                 -> Background regeneration starts
Successful regeneration -> New cached page served
```
This is not a timer that guarantees a new page every 60 seconds. A request generally triggers time-based regeneration. If regeneration fails, the last successful output can remain available and a later request can retry.

## 3. Pages Router example
```tsx
export async function getStaticProps() {
  const res = await fetch('https://api.example.com/products');
  if (!res.ok) throw new Error('Fetch failed');
  return {
    props: { products: await res.json() },
    revalidate: 60,
  };
}
export default function Products({ products }) {
  return <ul>{products.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

## 4. App Router example
```tsx
// app/products/page.tsx
export const revalidate = 60;
export default async function Products() {
  const res = await fetch('https://api.example.com/products', {
    next: { revalidate: 60 },
  });
  if (!res.ok) throw new Error('Fetch failed');
  const products = await res.json();
  return <ul>{products.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```
This is the conventional App Router ISR model with a statically renderable route. With newer opt-in Cache Components, use the corresponding `use cache` and `cacheLife` APIs instead of route segment revalidate configuration. Exact cache behavior depends on deployment and version.

## 5. On-demand revalidation
A CMS webhook can notify the application when a product changes. App Router supports `revalidatePath` and tag-based invalidation via `revalidateTag`. Protect webhook endpoints with authentication. Invalidation and immediate regeneration are not necessarily the same operation; behavior depends on API and invocation context.

## 6. Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Fast cached responses | Temporary stale data |
| No full rebuild for updates | Cache invalidation complexity |
| Lower server load than uncached SSR | Regeneration requires a supported runtime |

## 7. Use cases
Product catalogs, news articles, blogs and public landing pages. Avoid ISR for balances, checkout totals or data that must be correct for every request. A product description may use ISR while stock and final pricing are verified live.

## 8. Follow-up questions
**Does ISR regenerate all pages together?** No, regeneration can happen for individual cached routes.

**ISR vs SSG?** SSG output stays fixed until regeneration or deployment; ISR supports updating output after deployment.

**ISR vs SSR?** ISR serves cached output and regenerates as needed; uncached SSR renders per request.

**Does ISR work with static export?** No, regeneration requires runtime support.

