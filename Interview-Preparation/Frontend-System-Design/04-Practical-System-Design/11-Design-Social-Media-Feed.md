# Design Social Media Feed

## 1. Overview

Show a personalized stream of posts with reactions and comments. In an interview, clarify the scope first and explain the data flow before discussing individual libraries.

## 2. Requirements

**Functional:** Load feed, paginate, like, comment, refresh and report posts.

**Non-functional:** Smooth scrolling, stable ordering, low bandwidth, accessible interactions.

## 3. Architecture and component hierarchy

FeedPage → FeedList → PostCard → Media / ReactionBar / Comments; NewPostsBanner.

```mermaid
flowchart TD
  U[User interaction] --> V[Feature components]
  V --> S[Local UI state]
  V --> Q[Query or mutation layer]
  Q --> A[Backend API]
  A --> D[(Persistent storage)]
  A --> Q
  Q --> V
```

Keep presentation separate from data fetching and domain transformations. The backend enforces permissions and validates writes.

## 4. State management

Query cache stores cursor pages; normalize or deduplicate by post ID; local state for comment draft and expanded posts.

## 5. API design

GET /feed?cursor= returns items,nextCursor; PUT /posts/:id/like; DELETE /posts/:id/like; POST /posts/:id/comments.

These are proposed API contracts, not existing service endpoints. Return structured errors and validate permissions on the server.

## 6. Implementation example

```ts
const unique = [...new Map(
  pages.flatMap(p => p.items).map(post => [post.id, post])
).values()];
```

This snippet illustrates one core operation; surrounding imports, state, types and error handling depend on the application.

## 7. Performance and scalability

Use opaque server cursors and stable snapshot ordering. Fetch next page near viewport with IntersectionObserver, guard against duplicate fetches, virtualize long lists with measured heights. Lazy-load offscreen media.

## 8. Edge cases and reliability

New posts should not jump the scroll position: show a banner. Handle deleted posts, expired cursors, offline reactions and duplicate events. Optimistic likes must reconcile server counts and rapid toggles.

## 9. Design trade-offs

Infinite scroll increases engagement but makes navigation and footer access harder; offer load-more fallback. Ranked feeds need snapshot semantics to avoid missing items.

## 10. Common follow-up questions

**Why cursor pagination?**

More stable than offsets when items are inserted, provided ordering is stable.

**How to preserve scroll?**

Save anchor post ID and offset, restore after data loads.

## 11. Quick revision

Show a personalized stream of posts with reactions and comments. Query cache stores cursor pages; normalize or deduplicate by post ID; local state for comment draft and expanded posts. Infinite scroll increases engagement but makes navigation and footer access harder; offer load-more fallback. Ranked feeds need snapshot semantics to avoid missing items.
