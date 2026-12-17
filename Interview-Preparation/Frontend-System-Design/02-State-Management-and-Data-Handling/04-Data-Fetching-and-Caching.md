# Data Fetching and Caching

## Overview
A data-fetching architecture coordinates requests, loading states, cache reuse and freshness. The goal is to avoid duplicate work while keeping the UI consistent with the backend.

## Cache layers
| Layer | Purpose |
|---|---|
| Browser HTTP cache | Reuse HTTP responses according to headers |
| CDN | Cache eligible responses near users |
| Query cache | Reuse application-level remote data |
| Persistent storage | Optional offline data with explicit policy |

```mermaid
flowchart LR
 UI --> Cache[Query cache]
 Cache --> Client[HTTP client]
 Client --> API[Backend]
 API --> Client
 Client --> Cache
```

## Example: TanStack Query v5
```tsx
const reports = useQuery({
  queryKey: ['reports', tenantId, filters],
  queryFn: ({ signal }) => fetchReports(tenantId, filters, signal),
  staleTime: 60_000,
  gcTime: 5 * 60_000,
});
const save = useMutation({
  mutationFn: updateReport,
  onSuccess: () => queryClient.invalidateQueries({
    queryKey: ['reports', tenantId],
  }),
});
```
`staleTime` controls how long data is considered fresh. `gcTime` controls how long inactive cached queries remain before garbage collection. Stale data may still be displayed while refetching. RTK Query uses different configuration names and tag-based invalidation.

## Fetching strategies
Independent requests should start in parallel. Dependent requests wait only when a previous result is required. Prefetch likely next pages when the benefit outweighs network cost. Use skeletons for initial loading and subtle indicators for background refresh; preserve useful existing data on refetch failure.

## Invalidation and race conditions
Invalidate affected query keys after successful mutations. Direct cache updates can avoid a request when the server response is complete. Include every response-changing parameter in the key. Cancellation saves work when supported; query identity prevents an old search result from replacing a different query's result.

## Scenario: dashboard
Cache each widget by tenant, metric, time range and granularity. Fetch independent widgets in parallel with sensible concurrency limits. Use longer freshness for historical data and shorter freshness for live monitoring. Avoid a single global loading spinner when widgets can load independently.

## Follow-up questions
- **What is stale-while-revalidate?** Show cached data immediately and refresh it in the background according to policy.
- **How do you prevent duplicate requests?** Share a query client and consistent keys; query libraries can deduplicate concurrent requests for the same key.
- **When should you not cache?** Sensitive or rapidly changing data may need restrictive caching and explicit freshness requirements.
- **Does invalidation delete data?** Not necessarily; it marks matching queries stale and may trigger refetching.
