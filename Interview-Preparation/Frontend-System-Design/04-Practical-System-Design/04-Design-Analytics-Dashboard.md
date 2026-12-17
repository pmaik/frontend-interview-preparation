# Design Analytics Dashboard

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Date range, filters, KPI cards, charts, drill-down and export.

**Non-functional:** Independent widget failures, responsive layout, fast first useful content, tenant isolation.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

DashboardShell → FilterBar + WidgetGrid → KPI/Chart/Table widgets → query hooks → analytics API/BFF.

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

URL owns shared filters; query cache owns widget data; local state owns hover and chart zoom.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

GET /analytics/revenue?from=...&to=...&granularity=day → {points:[{time,value}],unit}; server validates tenant and range.

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
const results = useQueries({queries: widgets.map(widget => ({
  queryKey: ['analytics', widget.id, tenantId, filters],
  queryFn: ({signal}) => fetchWidget(widget.id, filters, signal),
  staleTime: 60_000
}))});
// Render each widget with its own loading/error/data state.
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Fetch independent widgets in parallel; aggregate on server; downsample large series; lazy-load chart library; virtualize detail tables; cache by tenant and filters.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

Timezone and daylight saving, missing vs zero values, partial failures, filter races, chart resize, export consistency. Clear tenant cache on logout or tenant switch.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

One aggregate endpoint reduces requests but couples widget failures; separate endpoints enable independent caching. BFF can combine both approaches.

## 10. Common interview follow-ups

How do you handle millions of points? Server aggregation and resolution-based sampling. How do you keep dashboard responsive? Separate urgent filter input from expensive chart updates.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
