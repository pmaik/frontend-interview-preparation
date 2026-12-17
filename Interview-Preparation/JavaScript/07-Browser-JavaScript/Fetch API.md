# Fetch API

## Overview
Fetch is a Promise-based browser API for HTTP requests. It resolves to a Response object when response headers are available. Reading the body is a separate asynchronous operation.

## GET and POST
```js
async function getUsers(signal) {
  const response = await fetch('/api/users', { signal });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
async function createUser(user) {
  const response = await fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user)
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
```
## Errors and cancellation
Fetch rejects for network failures, CORS failures and cancellation, not simply HTTP 404 or 500. JSON parsing can also reject. AbortController cancels supported fetch work; it does not undo server changes.
```js
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 5000);
try {
  await getUsers(controller.signal);
} finally {
  clearTimeout(timer);
}
```
## React race conditions
```jsx
useEffect(() => {
  const controller = new AbortController();
  let active = true;
  getUsers(controller.signal).then(data => {
    if (active) setUsers(data);
  }).catch(error => {
    if (active && error.name !== 'AbortError') setError(error);
  });
  return () => { active = false; controller.abort(); };
}, []);
```
For changing query parameters, include them in dependencies. Query libraries can handle caching, deduplication and retries.

## Important Points
- Response bodies are streams and normally consumed once; clone before consumption if needed.
- response.ok means status 200–299.
- credentials defaults to same-origin.
- no-cors does not bypass CORS; it typically gives an opaque response.
- Retry only when safe, especially for writes; use backoff.

## Follow-up Questions
**Why await response.json()?** The body may still be arriving and must be parsed.

**Fetch vs Axios?** Fetch is native; Axios offers conveniences such as interceptors and default HTTP error rejection.

**How avoid stale search results?** Cancel previous requests and/or ignore responses that no longer match the latest query.
