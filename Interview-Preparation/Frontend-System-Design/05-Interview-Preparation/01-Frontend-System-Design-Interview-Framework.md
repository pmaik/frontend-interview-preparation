# Frontend System Design Interview Framework

## 1. Overview

A frontend system design interview tests how you turn an unclear product requirement into a maintainable, reliable UI architecture. You are not expected to implement every component. Explain your decisions, alternatives and assumptions. Start simple and add complexity only when requirements justify it.

## 2. RADIO framework

| Step | What to discuss |
|---|---|
| R — Requirements | Users, features, constraints, scope |
| A — Architecture | Components, layers, boundaries, data flow |
| D — Data model | Entities, state ownership, relationships |
| I — Interface | API contracts, component interfaces, errors |
| O — Optimizations | Performance, security, accessibility, reliability |

This is a flexible framework, not a rigid script. Revisit earlier decisions when new constraints appear.

## 3. Managing a 45-minute interview

| Time | Activity |
|---|---|
| 0–5 min | Clarify requirements and scope |
| 5–15 min | Draw architecture and component hierarchy |
| 15–20 min | Define data model and state ownership |
| 20–30 min | Explain API contracts and main interaction |
| 30–40 min | Deep dive into bottlenecks and failure cases |
| 40–45 min | Summarize trade-offs and alternatives |

## 4. Worked example: analytics dashboard

### R — Requirements

Ask whether charts are live or historical, how many widgets are visible, how much data each chart receives, and whether filters are shared. Assume authenticated users, date filters, eight independent widgets and historical data with optional refresh. Export and dashboard editing are out of scope initially.

Say: “Before choosing the architecture, I would like to clarify the data volume, freshness requirements and the main user interactions.”

### A — Architecture

```mermaid
flowchart TD
    Page[Dashboard page] --> Filters[Shared filters]
    Page --> Grid[Widget grid]
    Grid --> W1[Chart widget]
    Grid --> W2[Table widget]
    Filters --> Query[Query cache and hooks]
    W1 --> Query
    W2 --> Query
    Query --> API[API service layer]
    API --> BFF[Backend API or BFF]
```

Keep each widget independently loadable and recoverable. The page owns shared filters; widgets own local interaction state. Use a shared API client for authentication and error normalization. A BFF is optional if aggregation or API adaptation becomes complex.

### D — Data model

```ts
type Filters = { from: string; to: string; granularity: string };
type Point = { timestamp: string; value: number };
type Widget = { id: string; metric: string; title: string };
```

Store shareable filters in the URL. Keep fetched points in a query cache, hover state inside charts and user preferences in a suitable persistent store. Do not duplicate query results into a global client store without a clear need.

### I — Interfaces

```http
GET /api/metrics?metric=cpu&from=2026-01-01&to=2026-01-02&granularity=hour
```

```json
{"points":[{"timestamp":"2026-01-01T00:00:00Z","value":42}],"unit":"percent"}
```

Agree on time zone, units, missing values, maximum range and error format. The backend must enforce tenant permissions. Use query keys containing all parameters that affect the response, and scope caches to the authenticated user or tenant.

### O — Optimizations

- Fetch independent widgets in parallel; limit concurrency if backend capacity requires it.
- Aggregate points on the server to match chart resolution.
- Cancel obsolete requests when filters change; prevent stale results from replacing newer ones.
- Virtualize large tables and lazy-load heavy chart modules.
- Preserve successful widgets when one request fails; offer a retry per widget.
- Measure interaction latency, request duration and error rate before optimizing.

## 5. How to communicate decisions

Use this pattern: **requirement → choice → reason → drawback → mitigation**.

Example: “Since the dashboard is authenticated and highly interactive, I would start with CSR. This keeps deployment simple, but initial loading can be slower. I would split the bundle and load independent widgets in parallel. If initial rendering becomes a measured problem, I would evaluate server rendering.”

When challenged, acknowledge the changed requirement and adjust the design instead of defending the original choice blindly.

## 6. Common mistakes

- Starting with Redux, microfrontends or WebSocket before understanding requirements.
- Drawing only backend services and ignoring UI state, accessibility and component boundaries.
- Claiming every optimization improves performance without measurement.
- Ignoring loading, empty, error, offline and permission states.
- Spending the entire interview on one component.

## 7. Follow-up questions

**What if requirements are unclear?** State reasonable assumptions, confirm them and keep the architecture adaptable.

**Should I write code?** Use small snippets for difficult interactions or interfaces; prioritize architecture unless the interviewer asks for implementation.

**What if the interviewer changes scale?** Identify the new bottleneck and explain the smallest useful change, such as server aggregation or cursor pagination.

## 8. Quick revision

Clarify → draw → model → define interfaces → deep dive → summarize. Explain why, not only what. End by stating the biggest trade-off and what you would measure next.
