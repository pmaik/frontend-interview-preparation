# Design Infinite Scroll

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Load more feed items near the bottom, retry failed pages and preserve scroll position.

**Non-functional:** Smooth scrolling, bounded DOM size, no duplicate requests or records.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

FeedPage → FeedList → FeedItem; sentinel triggers useInfiniteQuery → feed API.

```mermaid
flowchart TD
  A[User interaction] --> B[Feature components]
  B --> C[Feature hooks and state]
  C --> D[API client and query cache]
  D --> E[Backend services]
  E --> D
  D --> C
  C --> B
```

Keep rendering components separate from network logic. The feature hook coordinates requests and exposes data, status and actions. The backend remains authoritative for permissions and persisted data.

## 4. State management

Server pages in query cache; local scroll position and filters; cursor belongs to each page.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

GET /feed?cursor=abc&limit=20 → {items,nextCursor}; null means end. Use stable ordering by timestamp and ID.

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
const feed = useInfiniteQuery({
  queryKey: ['feed', filters], initialPageParam: null,
  queryFn: ({pageParam, signal}) => getFeed(filters, pageParam, signal),
  getNextPageParam: last => last.nextCursor ?? undefined
});
useEffect(() => {
  const node = sentinel.current;
  if (!node) return;
  const observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting && feed.hasNextPage && !feed.isFetching)
      feed.fetchNextPage();
  }, {rootMargin: '300px'});
  observer.observe(node);
  return () => observer.disconnect();
}, [feed.hasNextPage, feed.isFetching, feed.fetchNextPage]);
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Prefetch near viewport; virtualize long lists; deduplicate by stable ID; cap cached pages when memory matters. Preserve anchor when prepending items.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

Repeated sentinel triggers, deleted items, changing filters, end of list, failed page, browser back. Offer Load more button for keyboard users.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

Cursor pagination handles changing feeds better than offsets but cannot jump directly to page 20. Virtualization limits DOM, not downloaded data.

## 10. Common interview follow-ups

How do you prevent duplicate requests? Guard fetching and use a single query owner. How do you restore scroll? Save item anchor and restore after data is available.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
