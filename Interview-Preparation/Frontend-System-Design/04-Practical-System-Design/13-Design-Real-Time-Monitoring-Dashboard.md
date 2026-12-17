# Design Real Time Monitoring Dashboard

## 1. Overview

Display live metrics, historical graphs and alerts for infrastructure. In an interview, clarify the scope first and explain the data flow before discussing individual libraries.

## 2. Requirements

**Functional:** Select time range, granularity and resource; show min/max/avg, live updates, alert status.

**Non-functional:** Bounded memory, responsive charts, correct timestamps, partial failure isolation.

## 3. Architecture and component hierarchy

Dashboard → FilterBar → WidgetGrid → ChartWidget / AlertWidget; query layer and live connection manager.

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

URL owns filters; query cache stores historical series keyed by resource/range/granularity; bounded live buffer per series; local hover state.

## 5. API design

GET /metrics?resource=&from=&to=&step=; SSE /metrics/live or WebSocket subscription; events include seriesId, timestamp, sequence and value.

These are proposed API contracts, not existing service endpoints. Return structured errors and validate permissions on the server.

## 6. Implementation example

```ts
function appendPoint<T>(points: T[], point: T, limit = 1000) {
  return [...points, point].slice(-limit);
}
```

This snippet illustrates one core operation; surrounding imports, state, types and error handling depend on the application.

## 7. Performance and scalability

Aggregate on server to match chart pixel width; preserve min/max spikes rather than averaging everything. Batch live updates at a reasonable cadence, use Canvas for dense plots, memoize expensive transformations and pause hidden widgets.

## 8. Edge cases and reliability

Fetch snapshot with sequence watermark, replay newer events and deduplicate; reconnect with last sequence or refetch if replay unavailable. Distinguish missing data from zero. Display stale timestamp and per-widget errors.

## 9. Design trade-offs

SSE suits one-way metrics; WebSocket suits interactive subscriptions. Higher granularity improves detail but increases payload and render cost. Ring buffers avoid unbounded growth.

## 10. Common follow-up questions

**How to handle 100k points?**

Server aggregation, bounded buffers and appropriate renderer.

**How to avoid gaps after reconnect?**

Resume from sequence or refetch authoritative snapshot.

## 11. Quick revision

Display live metrics, historical graphs and alerts for infrastructure. URL owns filters; query cache stores historical series keyed by resource/range/granularity; bounded live buffer per series; local hover state. SSE suits one-way metrics; WebSocket suits interactive subscriptions. Higher granularity improves detail but increases payload and render cost. Ring buffers avoid unbounded growth.
