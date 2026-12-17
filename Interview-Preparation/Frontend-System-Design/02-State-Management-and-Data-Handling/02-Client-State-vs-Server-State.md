# Client State vs Server State

## Overview
Client state is owned by the frontend. Server state is remote information whose authoritative version lives on the server. Server state can change without the current browser knowing, so it needs freshness, caching and synchronization policies.

| Aspect | Client state | Server state |
|---|---|---|
| Owner | Browser/application | Backend |
| Examples | Theme, draft input | Users, orders, reports |
| Updates | Local actions | Requests, other users, events |
| Challenges | Sharing, consistency | Staleness, network errors, races |
| Tools | useState, Redux, Context | TanStack Query, RTK Query |

## Data flow
```mermaid
flowchart LR
 UI --> Query[Query cache]
 Query --> API[Backend API]
 API --> Query
 Query --> UI
 UI --> Draft[Local draft]
```

## Practical example
A profile editor loads server data but keeps unsaved edits locally. Do not overwrite a dirty draft whenever a background refetch finishes. On successful save, invalidate the profile query or update it using the authoritative response.

```tsx
function Profile({ id }: { id: string }) {
  const query = useQuery({ queryKey: ['profile', id],
    queryFn: () => getProfile(id) });
  if (query.isPending) return <p>Loading...</p>;
  if (query.isError) return <p>Could not load profile</p>;
  return <ProfileForm key={id} initial={query.data} />;
}
```
ProfileForm initializes its own draft and handles conflicts explicitly. A key resets the form when the profile ID changes, not on every refetch.

## Design decisions
Use URL state for filters that should be shareable. Use local state for unsaved form edits. Use a query cache for remote data. In multi-tenant applications include tenant scope in cache keys and clear private caches on logout or account switching.

## Follow-up questions
- **Can Redux store server data?** Yes, but plain slices require manual cache lifecycle management; RTK Query provides dedicated server-state functionality.
- **What is stale data?** Cached data that may no longer match the server; it is not necessarily incorrect.
- **Should we copy query data into useState?** Usually no; a deliberately editable draft is a valid exception.
- **How do you handle two users editing the same record?** Use server-side version checks, surface conflicts and let users reconcile changes.
