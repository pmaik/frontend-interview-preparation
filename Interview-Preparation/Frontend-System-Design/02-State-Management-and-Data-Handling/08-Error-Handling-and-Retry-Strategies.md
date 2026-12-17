# Error Handling and Retry Strategies

## Overview
A reliable frontend handles failures at the right layer, preserves useful UI and gives users a clear recovery path. Retrying every failure is not a good strategy.

| Failure | Recommended behavior |
|---|---|
| 400 / 422 | Show validation errors |
| 401 | Refresh session if supported or sign in |
| 403 | Show permission error |
| 404 | Show not-found state |
| 429 | Respect Retry-After and limit retries |
| 502 / 503 / 504 | Consider bounded retries for safe operations |
| Offline | Show offline state and preserve drafts |
| Render exception | Error boundary and recovery UI |

## Architecture
```mermaid
flowchart TD
 A[HTTP client] --> B[Normalize errors]
 B --> C[Query retry policy]
 C --> D[Feature-specific UI]
 D --> E[User recovery]
 B --> F[Sanitized monitoring]
```

## Example: query retry policy
```ts
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: (count, error) => {
        if (count >= 2) return false;
        return error instanceof HttpError &&
          [502, 503, 504].includes(error.status);
      },
      retryDelay: attempt =>
        Math.min(1000 * 2 ** attempt, 10000) * (0.5 + Math.random() * 0.5),
    },
    mutations: { retry: false },
  },
});
```
This deliberately conservative example retries only selected HTTP errors. A production policy may include transient network errors and 429 with Retry-After parsing, but should exclude cancellation and permanent errors. Exponential backoff increases the wait between attempts; jitter prevents many clients retrying together.

## UI strategy
Use field-level messages for validation, inline errors for failed widgets, and a page-level fallback when the entire screen cannot work. Error boundaries catch rendering errors in descendants, not arbitrary async callbacks or event handlers. Handle request errors through query state or explicit try/catch. Preserve existing data during background failures and show when it was last updated.

## Monitoring and recovery
Capture endpoint category, status, duration, request ID and app version without secrets or personal payloads. Use timeouts and cancellation. Avoid retry storms across multiple layers. For writes, retry only with a safe contract such as idempotency keys; a timeout does not prove the server failed to process a request.

## Follow-up questions
- **Why not retry all errors?** Permanent errors will not improve and retries can overload the server.
- **What is a retry storm?** Many clients retrying together, increasing load during an outage.
- **How do you handle partial dashboard failure?** Isolate widgets and provide independent loading, error and retry states.
- **How do you debug production API failures?** Inspect network status, request IDs, timing and sanitized logs; correlate with backend monitoring and reproduce safely.
