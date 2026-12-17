# Design Google Calendar

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Week/month views, create/edit/delete events, drag and resize, recurring events.

**Non-functional:** Accurate time zones, responsive interactions, accessible editing, consistent updates.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

CalendarShell → Toolbar + CalendarGrid → DayColumn + EventCard; EventEditor modal; query hook loads visible range.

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

URL owns view and date; query cache owns events; local state owns drag preview and form draft.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

GET /events?start=...&end=...&timezone=...; POST /events; PATCH /events/:id with version; DELETE /events/:id. Return overlapping events, not only events starting in range.

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
function overlaps(a, b) {
  return a.start < b.end && b.start < a.end;
}
// Use half-open intervals [start, end).
// Sort by start, then assign each event to the first free column.
function assignColumns(events) {
  const ends = [];
  return [...events].sort((a,b) => a.start-b.start).map(event => {
    let col = ends.findIndex(end => end <= event.start);
    if (col === -1) col = ends.length;
    ends[col] = event.end;
    return {...event, col};
  });
}
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Fetch only visible range plus small prefetch window; compute overlap groups and widths per group; use CSS grid; update drag preview locally and persist on drop.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

DST, all-day events, recurring exceptions, cross-midnight events, overlapping events, concurrent edits. Store instants plus IANA timezone for timed recurrence; all-day dates remain calendar dates. Provide keyboard alternatives to drag.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

Optimistic drag is responsive but needs rollback on conflict. Server expansion of recurrence simplifies client logic; client expansion can support offline use but risks inconsistencies.

## 10. Common interview follow-ups

How to render overlaps? Group connected overlapping intervals, assign columns and compute group width. How to handle recurring events? Store recurrence rule and exceptions, expand within visible range.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
