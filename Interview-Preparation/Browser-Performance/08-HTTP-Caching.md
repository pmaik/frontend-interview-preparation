# HTTP Caching

## Overview
HTTP caching allows browsers and shared caches to reuse responses according to HTTP headers. A fresh cached response can be reused without contacting the origin. A stale response may be revalidated using validators such as ETag or Last-Modified, avoiding a full download when unchanged.

## 1. Cache-Control directives
| Directive | Meaning |
|---|---|
| max-age=3600 | Freshness lifetime of 3600 seconds |
| s-maxage=600 | Freshness lifetime for shared caches, overriding max-age there |
| public | Allows shared caching subject to other rules |
| private | Restricts storage to private caches |
| no-cache | May store, but must validate before reuse |
| no-store | Do not store the response in HTTP caches |
| immutable | Fresh response is not expected to change |
| must-revalidate | Once stale, do not reuse without successful validation |
| stale-while-revalidate=60 | Allows stale reuse during background validation within the window |

Freshness uses response age, not simply time since the user opened the page. Other HTTP rules also determine cacheability.

## 2. ETag and conditional requests
```http
HTTP/1.1 200 OK
Cache-Control: no-cache
ETag: "report-v5"
```
On a later request:
```http
GET /report HTTP/1.1
If-None-Match: "report-v5"
```
If unchanged, the server can return `304 Not Modified` without a representation body. The cache updates metadata and reuses its stored body. If changed, the server returns the new representation, typically with status 200.

Last-Modified and If-Modified-Since provide timestamp-based validation. ETag is an opaque validator and can be strong or weak. If both conditional headers are supplied, If-None-Match takes precedence for this validation.

## 3. Recommended static asset strategy
```http
# app.8f2a.js
Cache-Control: public, max-age=31536000, immutable

# index.html
Cache-Control: no-cache
```
Content-hashed assets get new URLs when their contents change. HTML revalidates so it can discover new asset URLs. Keep old chunks available during deployments to avoid breaking users with older HTML or open sessions.

## 4. Private data and Vary
```http
Cache-Control: private, no-store
```
Use an appropriate policy for sensitive responses. `private` alone still allows browser storage. `Vary: Accept-Encoding` tells caches that the selected representation depends on that request header. Shared caches must not accidentally reuse one user's response for another user. Avoid treating Vary as a complete security solution.

## 5. Fetch cache modes
```js
fetch('/api/report', { cache: 'no-store' });
fetch('/api/report', { cache: 'no-cache' });
```
In browsers, no-store bypasses the HTTP cache and avoids updating it; no-cache requests validation when a matching entry exists. Frameworks and service workers can introduce separate caching behavior. These request options are not a substitute for correct server response headers.

## 6. Debugging in DevTools
Inspect Cache-Control, ETag, Age and Vary in Network response headers. Compare transferred bytes, status 304, memory/disk cache indicators and request timing. Disable cache in DevTools only for cold-load tests; also measure normal repeat visits. A 304 still incurs a network round trip, unlike a fresh local cache hit.

## Important Points to Remember
- no-cache does not mean no storage.
- A fresh cache hit may avoid a network request entirely.
- HTTP cache and service worker Cache Storage are separate mechanisms.
- CDN caching depends on configuration as well as HTTP headers.
- Never cache personalized data publicly without a correct, authorized isolation design.

## Common Follow-up Questions
**ETag vs max-age?** ETag validates whether content changed; max-age determines freshness lifetime.

**200 from cache vs 304?** A fresh cached 200 can be reused locally; 304 is a network validation response.

**How do you cache a React production build?** Long-lived immutable hashed assets, revalidated HTML, and safe deployment retention of older chunks.

**Why is no-store different from no-cache?** no-store prohibits storage; no-cache permits storage but requires validation before reuse.
