# Architecture Trade-offs

## 1. Overview

There is no universally best architecture. A good decision satisfies the current requirements while keeping complexity manageable. Explain the alternative, the cost of your choice and when you would change it.

Use: “Given X, I choose Y because Z. The downside is A, which I would mitigate with B.”

## 2. Important comparisons

### 1. CSR vs SSR

- **First approach:** Authenticated interactive UI with modest initial-load requirements.
- **Second approach:** Public or personalized pages needing initial HTML.
- **Trade-off:** SSR adds server work; CSR can delay content. Measure LCP and server latency.

### 2. SSR vs SSG/ISR

- **First approach:** Request-specific data or permissions.
- **Second approach:** Public content that can be reused or refreshed periodically.
- **Trade-off:** Static caching improves reuse but introduces freshness and invalidation concerns.

### 3. Context vs Redux

- **First approach:** Low-frequency shared values such as theme.
- **Second approach:** Complex shared client state with many update paths.
- **Trade-off:** Context consumers update when provider value changes; Redux adds store conventions and selectors.

### 4. Redux Toolkit vs Zustand

- **First approach:** Teams needing structured reducers, middleware and tooling.
- **Second approach:** Smaller shared stores with lightweight actions.
- **Trade-off:** Both can scale; choose based on conventions, debugging and team needs.

### 5. RTK Query vs TanStack Query

- **First approach:** Existing Redux Toolkit application.
- **Second approach:** Server-state caching without a Redux dependency.
- **Trade-off:** Both handle caching and invalidation; compare integration and team familiarity.

### 6. REST vs GraphQL

- **First approach:** Stable resource-oriented APIs and straightforward HTTP semantics.
- **Second approach:** Clients need flexible selections across related data.
- **Trade-off:** GraphQL adds schema and cache complexity; REST can overfetch or require multiple requests.

### 7. Polling vs SSE/WebSocket

- **First approach:** Updates can wait and simplicity matters.
- **Second approach:** Low-latency server push; WebSocket for bidirectional communication.
- **Trade-off:** Push requires reconnect, ordering and infrastructure; polling wastes requests when idle.

### 8. Modular monolith vs microfrontends

- **First approach:** One team or coordinated releases.
- **Second approach:** Independent teams need independently deployable UI domains.
- **Trade-off:** Microfrontends add runtime integration, shared dependency and consistency costs.

### 9. Monorepo vs multirepo

- **First approach:** Shared packages and coordinated changes.
- **Second approach:** Strong repository isolation or independent ownership.
- **Trade-off:** Monorepos need build boundaries and affected CI; multirepos need package version coordination.

### 10. Pagination vs infinite scroll

- **First approach:** Task-oriented browsing and predictable navigation.
- **Second approach:** Discovery feeds with continuous browsing.
- **Trade-off:** Infinite scroll needs restoration and accessible alternatives; pagination adds navigation steps.

### 11. Client vs server filtering

- **First approach:** Small already-loaded dataset.
- **Second approach:** Large datasets or permission-sensitive queries.
- **Trade-off:** Client filtering is immediate but cannot search unloaded records; server filtering adds latency.

### 12. Optimistic vs pessimistic updates

- **First approach:** Reversible low-risk actions like reactions.
- **Second approach:** Payments or actions requiring confirmed results.
- **Trade-off:** Optimism needs rollback and conflict handling; waiting gives clearer certainty.

### 13. Controlled vs uncontrolled components

- **First approach:** UI must react to each input change.
- **Second approach:** Simple forms or DOM-managed input with fewer updates.
- **Trade-off:** Controlled inputs simplify coordination; uncontrolled inputs can reduce render work.

### 14. Custom vs third-party components

- **First approach:** Unique behavior or strict constraints.
- **Second approach:** Established complex widgets with suitable accessibility.
- **Trade-off:** Custom code costs maintenance; libraries add dependencies and customization limits.

### 15. Client vs server validation

- **First approach:** Immediate user feedback.
- **Second approach:** Authoritative validation and business rules.
- **Trade-off:** Use both; client validation is bypassable.

### 16. Local vs global state

- **First approach:** State used by a small subtree.
- **Second approach:** Shared state needed across distant features.
- **Trade-off:** Global state adds coupling; local state may require lifting or composition.

### 17. Eager vs lazy loading

- **First approach:** Critical above-the-fold functionality.
- **Second approach:** Heavy optional or below-the-fold features.
- **Trade-off:** Lazy loading saves initial work but may introduce interaction delays.

### 18. Offset vs cursor pagination

- **First approach:** Small stable lists and direct page jumps.
- **Second approach:** Large changing feeds with stable ordering.
- **Trade-off:** Offset may skip or duplicate items after changes; cursors complicate random access.

## 3. Practical decision examples

**Analytics dashboard:** Choose server-side aggregation and query caching instead of downloading raw events. This reduces transfer and rendering work but limits arbitrary client-side analysis. Allow drill-down requests when users need details.

**Multiple dashboards:** A monorepo can simplify shared UI and coordinated changes without requiring microfrontends. Independent deployment is a separate decision. Enforce package boundaries and affected builds to keep CI manageable.

**Live revenue estimation:** Debounce requests for rapidly changing fields, cancel obsolete requests and associate each response with the current inputs. Show the estimate as provisional; the backend recalculates the final value at submission.

## 4. Interview follow-ups

**Can I combine approaches?** Yes. A product catalog may use static rendering while its cart uses client state and checkout uses server validation.

**How do I justify a library?** Compare requirements, maintenance, accessibility, bundle impact, team familiarity and migration cost.

**When should I revisit a decision?** When measured performance, product requirements, team ownership or operational costs change.
