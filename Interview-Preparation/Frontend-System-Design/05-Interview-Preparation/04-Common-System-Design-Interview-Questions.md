# Common System Design Interview Questions

Use these short answers as speaking practice, not scripts to memorize. For experience-based answers, verify details and metrics against your actual work. Suggested designs elsewhere are hypothetical, not claims of implementation.

## Architecture

### 1. How would you structure a large React application?

Use feature-based modules with UI, hooks and API services close to their domain. Keep genuinely shared components and infrastructure separate. Enforce dependency boundaries and test feature interfaces.

### 2. How do you decide component boundaries?

Separate responsibilities and state ownership. Extract components when they represent a meaningful UI unit, reusable behavior or independently testable logic, not merely to reduce line count.

### 3. When would you choose microfrontends?

When independently owned domains genuinely require independent releases. Start with a modular monolith otherwise, because runtime integration and shared dependencies increase complexity.

### 4. How do you prevent circular dependencies?

Define allowed import directions, expose public module interfaces and use lint or dependency graph checks. Move shared contracts to a lower-level module rather than importing features into each other.

## State management

### 5. How do you choose local or global state?

Keep state near its consumers. Lift it to a common owner when needed; use a global store for truly cross-feature client state. Keep shareable filters in the URL.

### 6. Context or Redux?

Context is suitable for relatively stable shared values. Redux Toolkit is useful for complex shared updates, selectors and debugging. I would not add Redux solely to avoid passing a few props.

### 7. Should server data be stored in Redux?

Use a dedicated query cache such as RTK Query or TanStack Query for fetching, freshness and invalidation. Avoid duplicating the same response into ordinary reducers.

### 8. How do you prevent unnecessary context renders?

Split contexts by responsibility and update frequency, stabilize provider values where useful and colocate state. Memo does not block updates to a component that consumes changed context.

## API and data

### 9. How would you design an API layer?

Use a shared HTTP client for transport and normalized errors, domain services for endpoints and query hooks for caching. Components should not need to know authentication or transport details.

### 10. How do you prevent duplicate requests?

Use stable query keys and a shared query cache that deduplicates in-flight requests. Include all response-changing parameters and scope data to the user.

### 11. How do you handle race conditions?

Cancel obsolete requests with AbortController where supported and ignore results that no longer match the current request identity. Cancellation alone is not a complete correctness guarantee.

### 12. How do you handle cache invalidation?

Invalidate affected query keys after successful mutations or update known cached entities directly. Choose freshness windows based on the product and clear private caches on logout.

## Performance and scalability

### 13. How would you optimize a slow dashboard?

Measure network waterfalls and main-thread work first. Fetch independent widgets in parallel, aggregate data server-side, lazy-load heavy modules and optimize expensive rendering only where profiling shows a bottleneck.

### 14. How do you display 100,000 records?

Use server-side filtering, sorting and pagination. Virtualize visible rows if needed, preserve stable row IDs and avoid loading the full dataset into the browser.

### 15. How do you choose a rendering strategy?

Choose CSR for interactive authenticated screens when appropriate, SSR for request-specific initial HTML, and SSG or ISR for reusable public content. Measure actual performance and freshness.

### 16. How do you reduce bundle size?

Inspect a production bundle analyzer, remove unused dependencies, use tree-shakable imports and split optional features. Track compressed transfer size and JavaScript execution cost.

### 17. What are Core Web Vitals?

LCP measures loading of the largest eligible content element, INP measures interaction responsiveness and CLS measures unexpected layout shifts. Evaluate real-user data at the 75th percentile.

## Security and accessibility

### 18. How do you prevent XSS?

Render untrusted text safely, avoid unsafe HTML injection, sanitize required rich HTML and use CSP as defense in depth. Never treat frontend validation as a security boundary.

### 19. How do you protect authentication tokens?

Prefer a suitable secure session design, often HttpOnly Secure cookies with CSRF protection. Avoid unnecessary persistent JavaScript-readable secrets. Enforce authorization on the server.

### 20. What is CORS?

A browser policy controlling cross-origin access to responses. Configure allowed origins on the server. It is not authentication and does not prevent non-browser clients from calling an API.

### 21. How do you make a modal accessible?

Use dialog semantics, a meaningful label, focus management, keyboard dismissal when appropriate and restore focus on close. Prevent interaction with background content.

## Reliability and real-time

### 22. How do you handle partial dashboard failures?

Keep loading and error state per widget. Preserve successful data, show stale data with a clear indicator when appropriate and offer targeted retry.

### 23. When should requests be retried?

Retry transient failures with bounded exponential backoff and jitter. Respect Retry-After and avoid retrying unsafe mutations without idempotency support.

### 24. Polling, SSE or WebSocket?

Polling is simple for relaxed freshness. SSE suits one-way server updates. WebSocket suits frequent bidirectional communication. Consider reconnect and infrastructure costs.

### 25. How do you recover after disconnect?

Reconnect with backoff, resume from a sequence or event ID if supported, deduplicate events and fetch a fresh snapshot when gaps cannot be recovered.

## Testing and deployment

### 26. How would you define a testing strategy?

Use unit tests for pure logic, integration tests for user flows and API states, and E2E tests for critical journeys. Prioritize risk rather than coverage percentage alone.

### 27. How do you debug a production issue?

Collect reproduction steps, release version and sanitized logs. Check network, errors and recent changes. Mitigate impact, reproduce, fix, add a regression test and monitor the rollout.

### 28. How do you deploy safely?

Run lint, type checks, tests and production builds in CI. Deploy versioned assets, use staged rollout where possible and retain a compatible rollback artifact.

### 29. How do you handle chunk loading failures?

Keep old hashed assets available during deployment, avoid caching HTML indefinitely and provide a controlled refresh recovery for stale clients. Avoid infinite reload loops.

## Practical design

### 30. How would you design autocomplete?

Debounce input, cache suggestions by normalized query, cancel outdated requests and support keyboard selection. Show loading, empty and error states with accessible combobox semantics.

### 31. How would you design infinite scrolling?

Use cursor pagination and an intersection sentinel, guard concurrent fetches, deduplicate items and preserve scroll position. Add virtualization for long lists and an accessible load-more option.

### 32. How would you design a reusable data table?

Define typed column and row interfaces, stable row keys and controlled sorting/filtering when needed. Separate rendering from data fetching and support server pagination.

### 33. How would you design a chat UI?

Use a message cache, optimistic pending messages with client IDs, server acknowledgments and a reconnectable event stream. Handle duplicates, ordering and scroll anchoring.

### 34. How would you design a multi-step form?

Keep a shared draft, validate each step and validate everything on the server at submission. Persist drafts only when appropriate and prevent duplicate submissions.

### 35. How would you design a component library?

Start with design tokens and accessible primitives, define typed APIs, document examples and test behavior. Version changes and provide migration guidance.

### 36. How would you design an AI document chat UI?

Stream answer events, support cancellation and distinguish partial from completed responses. Display backend-provided source references with document and passage links; never invent citations.

## Experience-based preparation

### 37. Describe your monorepo migration at Tortoise.

I worked on combining three dashboards into a Next.js and TypeScript monorepo to improve code reuse and collaboration. I would explain shared package boundaries, migration sequencing and how we avoided coupling. Mention delivery improvements only if I can explain how they were estimated.

### 38. Describe your React upgrade at Tessell.

I worked on a phased React 17 to 19 upgrade, tracking dependency compatibility, performance and test coverage. I would explain the actual rollout steps and regressions I encountered, without claiming unverified performance gains.

### 39. Why migrate Firebase SDK access to REST APIs?

We removed direct UI dependency on Firebase data paths and queries by moving access behind REST APIs. This separated frontend contracts from storage details. I would discuss actual migration challenges and backend coordination.

### 40. Describe your monitoring graph work.

I built monitoring graphs supporting min, max and average values across eight granularities. I would explain how the selected range and granularity affect the displayed data, and distinguish implemented behavior from possible future optimizations.

### 41. Describe your interactive chart work at Media.net.

I worked on Visx line-chart drag-and-drop configuration so users could interact directly with reports. I would explain the actual interaction state, chart updates and how I assessed usability improvements.

### 42. Describe your live revenue estimation feature.

I worked on a multi-step deal form that displayed revenue estimates as users changed terms. I would explain how the form and API interacted, what the estimate represented and which validation rules were actually implemented.

### 43. Describe your metric suggestion feature.

I used Google Analytics interaction data to suggest frequently used metrics and dimensions via an API. This reduced the effort of configuring reports. The estimated 30% improvement refers to query setup time, not database execution time.

### 44. How did you use AI to improve engineering workflows?

I created AI rule files and reusable agent skills for the frontend repository to provide project-specific context to coding assistants. I would explain how rules were maintained, how outputs were reviewed and how repetitive review feedback was assessed.

## Final revision

Practice one answer in 60–90 seconds, then ask yourself: Why this approach? What alternative did I reject? What fails at scale? What would I measure? For past projects, use situation, task, action and result; be explicit about your own contribution.
