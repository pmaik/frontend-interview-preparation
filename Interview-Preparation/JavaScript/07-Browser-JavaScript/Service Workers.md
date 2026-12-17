# Service Workers

## Overview
A service worker is an event-driven worker that can intercept network requests from controlled pages, manage caches and support offline experiences. It runs independently of the page and has no direct DOM access.

## Lifecycle
Register, install, wait, activate, then control eligible clients. Updates can wait until old controlled pages close. skipWaiting and clients.claim can accelerate takeover but require careful version compatibility.
```js
// page
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js').catch(console.error);
}
```
```js
// sw.js: minimal offline shell example
const CACHE = 'shell-v1';
self.addEventListener('install', event => {
  event.waitUntil(caches.open(CACHE).then(cache => cache.add('/offline.html')));
});
self.addEventListener('fetch', event => {
  if (event.request.mode !== 'navigate') return;
  event.respondWith(fetch(event.request).catch(() => caches.match('/offline.html')));
});
```
This assumes offline.html was successfully cached. Production code needs versioned cleanup and careful routing.

## Cache strategies
| Strategy | Use |
|---|---|
| Cache first | Versioned static assets |
| Network first | Fresh content with offline fallback |
| Stale while revalidate | Fast cached content with background refresh |

## Important Points
- Requires secure context, normally HTTPS or localhost.
- Scope determines which pages can be controlled.
- Cache API is separate from the HTTP cache.
- Worker may be stopped between events; do not rely on global variables for durable state.
- Avoid caching sensitive authenticated responses without explicit safeguards.

## Follow-up Questions
**Service worker vs web worker?** Service workers handle lifecycle/network events for controlled clients; dedicated workers mainly offload computation.

**Does registration immediately control the current page?** Not necessarily; activation and client control are separate.

**Does a service worker run continuously?** No, the browser can terminate and restart it.
