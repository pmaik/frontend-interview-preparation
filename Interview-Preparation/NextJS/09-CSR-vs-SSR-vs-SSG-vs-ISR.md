# CSR vs SSR vs SSG vs ISR

## 1. Interview-ready overview
These strategies differ mainly in where and when initial content is generated. CSR renders content in the browser, SSR renders at request time on the server, SSG generates output ahead of requests, and ISR regenerates cached static output after deployment. Modern applications often combine them.

## 2. Comparison
| Factor | CSR | SSR | SSG | ISR |
|---|---|---|---|---|
| Content generation | Browser | Server per request | Ahead of requests | Ahead of requests + regeneration |
| Initial HTML | Often shell | Content | Content | Cached content |
| Freshness | Depends on API/cache | Request-time data | Generation-time data | Revalidation policy |
| SEO | More dependent on JS | Good potential | Good potential | Good potential |
| Server rendering cost | Low | Higher | Low per request | Occasional regeneration |
| Typical use | Interactive dashboard | Personalized initial page | Documentation | Product catalog |

These are typical characteristics, not guarantees. Network, caching, JS size and server latency influence actual performance.

## 3. Decision framework
- Does the initial HTML depend on user identity or request data? Consider SSR, or a static shell with authenticated client fetching.
- Is content public and rarely changed? Prefer SSG.
- Is public content updated periodically and can tolerate staleness? Consider ISR.
- Is content primarily interactive after login? CSR may be sufficient, with server rendering where useful.
- Must data be correct at the moment of a transaction? Fetch and validate it on the server at transaction time.

## 4. Practical e-commerce design
| Feature | Suggested approach | Reason |
|---|---|---|
| About page | SSG | Stable content |
| Product descriptions | ISR | Periodic updates |
| Personalized account page | SSR or CSR | User-specific data |
| Cart interactions | CSR | Immediate UI updates |
| Checkout validation | Server request | Authoritative price and stock |

## 5. Practical analytics dashboard
Use server rendering for the initial shell and useful summary when appropriate. Use Client Components for chart interactions and filters. Cache shared reference data and use a client query library for frequently refreshed reports. Virtualize large tables. Avoid caching private responses across users.

## 6. Common misconceptions
- SSR is not always faster than CSR: it may increase TTFB.
- SSG does not mean no JavaScript or interactivity.
- ISR is not guaranteed to refresh at an exact time.
- `use client` is not a switch that disables server pre-rendering.
- Server Components are not synonymous with SSR.
- Rendering strategy alone does not guarantee SEO rankings or good Core Web Vitals.

## 7. Follow-up questions
**Which strategy is fastest?** SSG/ISR often have fast initial delivery on cache hits, but measure LCP, INP, TTFB and JS cost rather than assuming.

**Can we use different strategies in one app?** Yes, per route and sometimes within a route through static shells, dynamic content and client fetching.

**What would you choose for a news website?** ISR for articles that tolerate short delays, SSR or live client fetching for rapidly changing sections.

**How would you choose in an interview?** Explain freshness, personalization, SEO, traffic, infrastructure cost and interaction requirements first; then choose the strategy and discuss trade-offs.

