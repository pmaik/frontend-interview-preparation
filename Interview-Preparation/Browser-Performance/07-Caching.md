# Caching

## Overview
Caching stores previously obtained or computed results so future requests can reuse them. It improves latency, reduces network traffic and backend load. The main challenge is keeping cached data sufficiently fresh and preventing incorrect or sensitive data from being reused.

## 1. Cache layers
| Layer | Example | Purpose |
|---|---|---|
| Browser HTTP cache | JS, CSS, images | Reuse HTTP responses |
| CDN cache | Static assets, public responses | Serve closer to users |
| Service worker Cache Storage | Offline app shell | Application-controlled response reuse |
| Client data cache | TanStack Query, RTK Query | Reuse server state |
| Application memoization | useMemo | Reuse computation within a component |

These layers have different lifetimes and invalidation rules. localStorage is persistent storage, not an automatic HTTP cache.

## 2. Common strategies
- Cache-first: return cached data if available; otherwise fetch. Good for versioned static assets.
- Network-first: attempt network, fall back to cache. Useful when freshness matters and offline fallback is acceptable.
- Stale-while-revalidate: return cached data quickly and refresh in the background.
- Network-only: useful for operations requiring fresh data or where reuse is inappropriate.

Service worker strategies must explicitly implement freshness, error handling and cache cleanup. Cache Storage does not automatically enforce HTTP freshness rules.

## 3. Client-side server state
```jsx
const { data, isPending, isFetching } = useQuery({
  queryKey: ['products', category, page],
  queryFn: ({ signal }) => fetchProducts(category, page, signal),
  staleTime: 60_000,
  gcTime: 300_000
});
```
In TanStack Query v5, staleTime controls when data becomes stale; gcTime controls how long inactive queries remain cached. Stale data can still be shown while refetching. Include all inputs that affect the response in the query key.

After a mutation, invalidate relevant queries or update cached data directly when safe. Do not invalidate unrelated queries unnecessarily.

## 4. Cache invalidation
Use content hashes for static assets, TTLs for time-based freshness, explicit invalidation after writes and versioned keys when schemas change. A TTL alone does not guarantee consistency. Consider stale data tolerance for each feature.

## 5. Practical dashboard scenario
Cache historical reports longer than live monitoring data. Include filters, time range and tenant identity in cache keys as appropriate. Deduplicate identical in-flight requests. Clear or isolate user-specific caches on logout and account changes. Avoid shared caching of private data unless the cache is explicitly designed and authorized for it.

## Important Points to Remember
- Cache hit means reusable data was found; miss requires retrieval or computation.
- Cache keys must represent the identity of the data.
- Freshness and retention are different concepts.
- Caching trades memory/storage and consistency complexity for speed.

## Common Follow-up Questions
**HTTP cache vs React Query cache?** HTTP cache follows response semantics; React Query manages application server state and refetching.

**What is cache invalidation?** Marking or removing cached data when it is no longer suitable for reuse.

**How do you prevent stale data after an update?** Invalidate or update affected keys, and refetch according to freshness requirements.
