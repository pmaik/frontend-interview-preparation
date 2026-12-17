# Design Trello Board

## 1. Overview

Organize cards into ordered columns and move them using drag and drop. In an interview, clarify the scope first and explain the data flow before discussing individual libraries.

## 2. Requirements

**Functional:** Create, edit, delete and move cards; keyboard movement; persist order.

**Non-functional:** Responsive dragging, consistent ordering across clients, accessible controls.

## 3. Architecture and component hierarchy

BoardPage → Board → Column → Card; DragOverlay renders the dragged card separately.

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

Normalize cards by ID; store ordered card IDs per column; keep drag preview local and canonical board in query cache.

## 5. API design

GET /boards/:id; PATCH /cards/:id/move {columnId, beforeId, version}; return canonical order and version.

These are proposed API contracts, not existing service endpoints. Return structured errors and validate permissions on the server.

## 6. Implementation example

```ts
function move(ids: string[], id: string, index: number) {
  const next = ids.filter(x => x !== id);
  next.splice(index, 0, id);
  return next;
}
```

This snippet illustrates one core operation; surrounding imports, state, types and error handling depend on the application.

## 7. Performance and scalability

Use dnd-kit or similar; calculate destination index after removing the card. Optimistically update both columns in one cache transaction. Use stable IDs, memoized cards and virtualization only if drag measurements support it.

## 8. Edge cases and reliability

Concurrent moves: server checks version and returns 409; refetch and reapply intent if valid. On failure roll back only the failed mutation, not newer moves. Provide keyboard alternatives and announce destination.

## 9. Design trade-offs

Integer positions are simple but may require renumbering; fractional ranks reduce writes but need occasional rebalance. Optimistic UI feels fast but requires reconciliation.

## 10. Common follow-up questions

**Why not use array index as key?**

Stable IDs preserve component identity during reorder.

**How to handle two users moving the same card?**

Server versions and canonical order; resolve conflicts explicitly.

## 11. Quick revision

Organize cards into ordered columns and move them using drag and drop. Normalize cards by ID; store ordered card IDs per column; keep drag preview local and canonical board in query cache. Integer positions are simple but may require renumbering; fractional ranks reduce writes but need occasional rebalance. Optimistic UI feels fast but requires reconciliation.
