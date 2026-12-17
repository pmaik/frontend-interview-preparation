# Design Data Table

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Display, sort, filter, paginate and select records; optionally resize columns and export.

**Non-functional:** Handle 100,000 records without loading all rows; accessible keyboard interaction.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

TablePage → Toolbar + DataTable → Header + VirtualRows + Pagination; query hook calls records API.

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

URL owns filters, sort and page; query cache owns records; local state owns column widths and selection.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

GET /records?page=1&size=50&sort=name&direction=asc&search=x → {items,total}; validate allowed sort fields on server.

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
const query = useQuery({
  queryKey: ['records', page, size, sort, search],
  queryFn: ({signal}) => getRecords({page,size,sort,search,signal}),
  placeholderData: keepPreviousData
});
const columns = useMemo(() => [
  {accessorKey: 'name', header: 'Name'},
  {accessorKey: 'status', header: 'Status'}
], []);
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Server-side sorting/filtering for large data; debounce search; virtualize if page sizes are large; stable row IDs and column definitions. Export large datasets through server jobs.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

Reset page when filters change; selection across pages; empty/error states; stale placeholder rows; concurrent edits. Use semantic table for read-only data; interactive grid requires keyboard model.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

Client sorting is instant for small data but incomplete for paginated data. Headless table libraries offer flexibility; full UI libraries reduce implementation effort.

## 10. Common interview follow-ups

How to select all filtered records? Store filter snapshot plus excluded IDs, not every row ID. How to avoid rerendering all rows? Profile first, then isolate state and memoize expensive rows.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
