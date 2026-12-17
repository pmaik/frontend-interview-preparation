# Data Fetching and Caching

**Interview priority: Very High**

## 1. Interview-ready overview

Next.js supports fetching data on the server and client. Server fetching can reduce browser waterfalls and keep credentials on the server. Client fetching is useful for interactive filters, polling and user-driven updates. Caching improves response time and reduces backend load, but introduces freshness and invalidation trade-offs.

## 2. App Router examples

``` tsx
// Server Component: explicitly cache public data
export default async function Page() {
  const res = await fetch('https://api.example.com/products', {
    next: { revalidate: 60 },
  });
  if (!res.ok) throw new Error('Failed to load products');
  const products = await res.json();
  return <pre>{JSON.stringify(products, null, 2)}</pre>;
}
```

The URL is illustrative. A revalidation interval is not a guarantee that data changes exactly every 60 seconds.

``` tsx
// Fresh request-time data (conventional App Router)
const res = await fetch(url, { cache: 'no-store' });
```

`no-store` bypasses the persistent fetch Data Cache. Identical GET fetches can still be deduplicated within a React render. Use explicit caching options rather than assuming defaults.

## 3. Cache layers (conventional App Router model)

  -------------------------------------------------------------------------------------------
  Layer                   What it stores                Scope
  ----------------------- ----------------------------- -------------------------------------
  Request memoization     Identical GET fetch results   One React render/request

  Data Cache              Cached server fetch results   Across requests, platform dependent

  Full Route Cache        Static HTML and RSC payload   Server

  Router Cache            RSC route segments            Browser memory
  -------------------------------------------------------------------------------------------

A dynamic route can still reuse explicitly cached data. A route's rendered output and its individual data requests are different cache layers. Router cache behavior varies by version and segment type.

## 4. Revalidation

-   Time-based: `next: { revalidate: 60 }`.
-   Tag-based: attach `next: { tags: ['products'] }` to a cached fetch and invalidate the tag after a mutation.
-   Path-based: `revalidatePath('/products')` from server-side mutation code.
-   `router.refresh()` requests fresh route output but does not itself invalidate the persistent Data Cache.

In modern Next.js versions, `revalidateTag('products', 'max')` uses stale-while-revalidate semantics. `updateTag` in supported versions is intended for immediate expiration from Server Actions when read-your-own-writes behavior is needed.

## 5. Parallel vs sequential fetching

``` tsx
const [users, reports] = await Promise.all([
  getUsers(),
  getReports(),
]);
```

Independent requests should usually run in parallel. Sequential fetching is necessary when the second request depends on the first. Use Suspense and loading boundaries for slow independent sections. Handle errors and empty states separately.

## 6. Pages Router comparison

  API                    When it runs
  ---------------------- ---------------------------------------
  getServerSideProps     Every page request
  getStaticProps         Build time, and regeneration with ISR
  getStaticPaths         Determines dynamic static paths
  Client query library   Browser, according to query policy

These Pages Router APIs are not used in App Router pages.

## 7. Version caveat

Next.js 15 changed default server fetch caching toward uncached behavior. Static prerendering may still occur. Next.js 16 also offers the opt-in Cache Components model with `use cache`, `cacheLife` and `cacheTag`, which changes some conventional route configuration assumptions. The examples here intentionally use the conventional App Router model, not Cache Components. Verify defaults against the project's installed version.

## 8. Practical decisions

Cache public product catalogs; fetch sensitive account balances with appropriate authorization and freshness. Never share personalized cached responses across users accidentally. For dashboard filters and polling, use TanStack Query or RTK Query when their client-side cache lifecycle is useful. Their cache is separate from Next.js server caches.

## 9. Common interview questions

**Does every fetch execute on each render?** Not necessarily; request memoization and persistent caching are distinct mechanisms.

**Can SSR use cached data?** Yes, dynamic rendering and data caching are independent decisions.

**How do you prevent stale data after mutation?** Invalidate the relevant server cache and update or invalidate any client query cache as needed.

**Should a Server Component call its own Route Handler?** Usually no. Call the shared server-side data function directly to avoid an unnecessary HTTP round trip.
