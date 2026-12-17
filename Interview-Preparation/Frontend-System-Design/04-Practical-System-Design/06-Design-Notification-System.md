# Design Notification System

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Unread badge, notification list, mark read, preferences and live updates.

**Non-functional:** Reliable counts, deduplication, low resource use, user-specific access.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

AppShell → NotificationBell + NotificationPanel; shared query cache and live event subscription.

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

Server owns read status and count; local state owns panel visibility; cache keyed by user.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

GET /notifications?cursor=...; GET /notifications/unread-count; PATCH /notifications/:id {read:true}; POST /notifications/mark-all-read.

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
const markRead = useMutation({
  mutationFn: id => api.markRead(id),
  onSuccess: () => {
    queryClient.invalidateQueries({queryKey: ['notifications']});
    queryClient.invalidateQueries({queryKey: ['unread-count']});
  }
});
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Use SSE or polling depending on latency needs; batch invalidations; paginate history; update badge independently; deduplicate events by ID.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

Multiple tabs, duplicate notifications, mark-all racing with new events, expired links, reconnect gaps. Announce important updates politely; avoid announcing every badge change.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

Polling is easy but wasteful at high frequency; SSE is good for one-way live updates. Optimistic counts improve responsiveness but require rollback or authoritative reconciliation.

## 10. Common interview follow-ups

How to keep count accurate? Use server count or versioned events and refetch after reconnect. How to handle mark-all? Define a server cutoff so newly arriving notifications remain unread.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
