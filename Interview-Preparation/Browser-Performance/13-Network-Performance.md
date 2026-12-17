# Network Performance

## Overview
Network performance concerns how quickly resources and API responses reach the browser. Latency, bandwidth, connection setup, server processing, resource priority and request dependencies all affect the user experience.

## 1. Request lifecycle
DNS lookup → connection setup → TLS negotiation (HTTPS) → request → server processing → first byte → response download. Reused connections can skip some setup steps. HTTP/3 combines transport and TLS establishment differently from TCP-based HTTP.

## 2. Key metrics
| Metric | Meaning |
|---|---|
| RTT | Round-trip network latency |
| TTFB | Time until the first response byte; includes more than server processing |
| Transfer size | Bytes transferred, including protocol-dependent overhead in browser reporting |
| Download time | Time spent receiving response content |

## 3. HTTP versions
HTTP/1.1 commonly uses multiple connections for concurrency. HTTP/2 multiplexes streams over one TCP connection, but packet loss can delay streams at the transport layer. HTTP/3 uses QUIC, which reduces cross-stream transport head-of-line blocking. None eliminates server bottlenecks or application-level waterfalls.

## 4. Avoid request waterfalls
```js
// Independent requests: start together
const [users, reports] = await Promise.all([
  fetch('/api/users').then(checkResponse),
  fetch('/api/reports').then(checkResponse)
]);
function checkResponse(response) {
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
```
Dependent requests may need sequencing. Consider an aggregated endpoint when repeated client-server round trips dominate latency. Limit concurrency for large batches.

## 5. Reduce unnecessary requests
Use server-state caching, request deduplication, debounced search, pagination and cancellation of obsolete requests. Use HTTP caching for reusable resources. Compress text responses and return only necessary fields.

## 6. Debugging a slow API
Open Chrome Network, select the request and inspect Timing. Separate queueing, DNS, connection, waiting and download. Compare cold and warm requests. If waiting dominates, investigate backend processing, network latency and CDN cache status; if download dominates, inspect response size and bandwidth.

## Important Points to Remember
- Promise.all does not make CPU-heavy JavaScript parallel.
- HTTP/2 does not mean unlimited concurrency.
- Aborting fetch does not guarantee server-side work stops.
- A fast API can still produce a slow UI if JSON parsing or rendering is expensive.

## Common Follow-up Questions
**How do you improve TTFB?** Reduce origin processing, use caching/CDN where appropriate and reduce connection or routing overhead.

**Latency vs bandwidth?** Latency is delay; bandwidth is data capacity per unit time.

**Should we combine all APIs?** No. Balance waterfalls against overfetching, caching and independent failure handling.
