# Rendering Strategies

## Overview

Choose rendering per route based on freshness, personalization, SEO, latency and infrastructure cost. A single application can combine CSR, SSR, SSG and ISR.

| Strategy | Best use | Cost or limitation |
|---|---|---|
| CSR | Authenticated dashboards | Initial JS and data waterfall |
| SSR | Personalized or fresh public pages | Request-time compute and TTFB |
| SSG | Documentation and stable landing pages | Build time and stale content |
| ISR | Public catalog with tolerable staleness | Regeneration and invalidation complexity |

## Design example: e-commerce

Use static or revalidated product descriptions, request-time rendering for genuinely personalized content, and client-side interaction for cart controls. Fetch authoritative stock and price before checkout. Never put private cart or account HTML in a shared public cache.

```mermaid
flowchart TD
  A[Route requirements] --> B{Personalized HTML needed?}
  B -->|Yes| C[SSR or client fetch]
  B -->|No| D{Content changes often?}
  D -->|No| E[SSG]
  D -->|Yes| F[ISR or SSR depending on freshness]
```

## Important architecture decisions

SSR can improve initial content visibility but does not eliminate hydration or JavaScript costs. Server Components are a component execution model, not another name for SSR. Streaming can deliver independent sections as they become ready; use meaningful loading boundaries and avoid layout shifts. Cache policies must be explicit because framework defaults differ by version.

## Interview follow-ups

**Is SSR always faster?** No. Server latency, hydration, cacheability and device speed matter. Compare field metrics rather than assuming a winner.

**Can static pages be interactive?** Yes. Client JavaScript can hydrate static HTML and fetch fresh data.

**What if ISR serves old prices?** Treat cached prices as informational and validate price and availability on the server before purchase.

**What would you choose for an internal dashboard?** Often CSR with cached API queries and a lightweight shell, unless initial server rendering provides a measured benefit.
