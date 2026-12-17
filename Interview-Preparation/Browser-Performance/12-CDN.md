# CDN (Content Delivery Network)

## Overview
A CDN is a distributed network of servers that delivers content from edge locations closer to users. It can reduce latency, origin load and repeated transfers by caching responses near users.

## How Does It Work?
1. A request is routed to an appropriate CDN edge.
2. On a cache hit, the edge returns a cached response.
3. On a cache miss, the edge requests the content from the origin or another cache layer.
4. The response may be cached according to CDN policy and HTTP headers.

## Practical configuration
```http
Cache-Control: public, max-age=31536000, immutable
```
Use this for versioned static assets such as app.a8f3.js. HTML generally needs shorter freshness or revalidation so users receive current asset references.

## Important concepts
- Cache key: usually includes URL and may include selected headers or query parameters.
- TTL: duration a cached response remains fresh.
- Purge: invalidate cached content before its normal expiry.
- Edge compression and image transformations can reduce transfer size.
- Personalized responses must not accidentally be shared across users. Use appropriate private/no-store policies and CDN configuration.

## Common Follow-up Questions
**CDN vs browser cache?** CDN cache is shared infrastructure; browser cache is local to a browser context.

**Does a CDN improve every request?** No. Uncacheable requests may still require origin processing, although connection and routing improvements can help.

**How do you debug a cache miss?** Inspect Age, Cache-Control and provider-specific cache status headers, and check the cache key and TTL.
