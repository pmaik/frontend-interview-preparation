# Pagination and Infinite Scrolling

## Overview
Large datasets should be fetched in smaller chunks. Pagination limits network payloads and memory usage. Virtualization separately limits the number of rendered DOM elements.

| Strategy | Best for | Trade-off |
|---|---|---|
| Offset pagination | Admin tables, page jumps | Shifting records can cause duplicates or omissions |
| Cursor pagination | Feeds, changing datasets | Arbitrary page jumps are harder |
| Infinite scroll | Discovery feeds | Navigation and accessibility need care |
| Load more | Accessible incremental browsing | Requires explicit interaction |

## API contract
```text
GET /reports?limit=25&cursor=opaque-token
{ items: [...], nextCursor: "next-token" }
```
The backend should use stable ordering with a unique tie-breaker. Treat cursors as opaque values; reset pagination when filters or sorting change.

## Example: infinite query
```tsx
const query = useInfiniteQuery({
  queryKey: ['reports', filters],
  initialPageParam: null as string | null,
  queryFn: ({ pageParam, signal }) => fetchPage(filters, pageParam, signal),
  getNextPageParam: last => last.nextCursor ?? undefined,
});
const rows = query.data?.pages.flatMap(page => page.items) ?? [];
function loadMore() {
  if (query.hasNextPage && !query.isFetching) query.fetchNextPage();
}
```
Use IntersectionObserver on a sentinel to call loadMore, disconnect it on cleanup, and provide a visible button as an accessible fallback. Handle next-page errors separately from initial errors. Deduplicate records by stable ID if the backend can return overlaps.

## Architecture decisions
For a 50,000-row analytics table, use server-side filtering and sorting, page-sized requests, and virtualization if the rendered page is large. For a social feed, cursor pagination plus incremental loading works better. Bound cached pages for very long sessions, but account for scroll restoration when evicting old pages.

## Follow-up questions
- **Pagination vs virtualization?** Pagination reduces fetched data; virtualization reduces rendered elements. They can be combined.
- **How do you prevent multiple next-page requests?** Guard against in-flight fetches and use a consistent query key.
- **How do you preserve scroll position?** Store navigation state and restore by stable item ID or measured offset once data is available.
- **What happens when filters change?** Reset cursor/page, use a new query key and cancel obsolete requests where possible.
