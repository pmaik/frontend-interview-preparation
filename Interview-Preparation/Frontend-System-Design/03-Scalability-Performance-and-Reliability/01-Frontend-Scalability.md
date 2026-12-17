# Frontend Scalability

## Overview

Frontend scalability means an application can handle growing users, data, features and engineering teams without unacceptable performance or maintenance costs. It is not just about supporting more traffic.

## Design approach

- Split the application into domain features with explicit public interfaces. Avoid a global shared folder containing business logic from every feature.
- Serve versioned static assets through a CDN. Scale API services independently; a frontend cannot solve backend capacity problems alone.
- Keep large datasets on the server. Use server-side filtering, sorting and cursor pagination; virtualize visible rows when necessary.
- Cache server state by resource identity and filters. Invalidate after mutations and isolate private data by user or tenant.
- Use route-level code splitting and load expensive charting libraries only when needed.
- Establish ownership, tests and dependency boundaries before considering microfrontends.

```mermaid
flowchart TD
  U[Browser] --> C[CDN static assets]
  U --> B[API gateway or BFF]
  B --> R[Reports service]
  B --> A[Accounts service]
  R --> D[(Database)]
```

## Example: analytics dashboard

For 100,000 report rows, request only the current page and aggregate chart data on the server. Keep filters in the URL so views can be shared. Cache queries by tenant, filters and page. Render independent widgets with separate loading and error states. Limit concurrent requests and cancel obsolete searches. Use a worker for expensive client-side calculations only if profiling shows CPU contention.

| Decision | Trade-off |
|---|---|
| Modular monolith | Simple deployment; teams must coordinate releases |
| Microfrontends | Independent ownership; integration and runtime overhead |
| BFF | Tailored responses; additional service to maintain |
| Client caching | Faster repeat visits; freshness and invalidation complexity |

## Interview follow-ups

**How would you scale from 10 to 100 developers?** Define domain ownership, shared design tokens, package boundaries, automated checks and incremental builds. Adopt independent deployments only when coordination is a measured bottleneck.

**Does virtualization reduce API traffic?** No. It reduces rendered DOM nodes. Pagination or server-side aggregation reduces transferred data.

**How do you measure success?** Track p75 Core Web Vitals, API latency, error rate, bundle size and deployment lead time against agreed targets.
