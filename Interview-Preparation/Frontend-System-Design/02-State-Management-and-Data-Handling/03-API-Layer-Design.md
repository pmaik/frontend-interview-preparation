# API Layer Design

## Overview
An API layer separates UI components from HTTP details. It centralizes common request behavior while keeping feature-specific endpoints and data transformations close to their features.

```mermaid
flowchart TD
 UI[React components] --> Hooks[Feature query hooks]
 Hooks --> Service[Feature API service]
 Service --> Client[Shared HTTP client]
 Client --> Backend[Backend or BFF]
```

## Folder structure
```text
src/
  shared/api/client.ts
  features/reports/api/reports.ts
  features/reports/api/queries.ts
  features/reports/model/types.ts
  features/reports/components/
```

## Example: shared fetch client
```ts
class HttpError extends Error {
  constructor(public status: number) { super(`HTTP ${status}`); }
}
async function request<T>(path: string, options: RequestInit = {}): Promise<T> {
  const res = await fetch(`/api${path}`, {
    ...options, credentials: 'same-origin',
    headers: { Accept: 'application/json', ...Object.fromEntries(new Headers(options.headers)) },
  });
  if (!res.ok) throw new HttpError(res.status);
  if (res.status === 204) return undefined as T;
  return res.json();
}
const getReports = (signal?: AbortSignal) =>
  request<Report[]>('/reports', { signal });
```
This simplified client assumes JSON or 204 responses. TypeScript generics do not validate runtime data; use a schema validator for untrusted responses. For JSON POST requests set Content-Type and serialize the body. Handle CSRF when cookie-based authentication requires it.

## Design decisions
- Centralize base URL, authentication policy, error normalization and request tracing.
- Keep domain-specific mapping in feature services; avoid a giant shared API file.
- Pass AbortSignal through query functions to cancel obsolete requests.
- Avoid logging tokens or personal data. Never put server secrets in frontend environment variables.
- A backend-for-frontend (BFF) can aggregate APIs and hide backend complexity, but adds an operational layer.

## API contract
Agree on request parameters, response shape, pagination, error format and versioning with backend engineers. Prefer generated types from OpenAPI where appropriate, and validate critical responses at runtime. Use additive changes for backward compatibility.

## Follow-up questions
- **Fetch vs Axios?** Fetch is built in; Axios offers conveniences such as interceptors. Both can support a clean API layer.
- **How do you handle expired tokens?** Coordinate one refresh request for concurrent failures, retry eligible requests once and sign out if refresh fails. Do not blindly replay unsafe mutations.
- **Why use an adapter?** It isolates backend response changes from UI components.
- **How do you test the API layer?** Mock network responses, including errors, cancellation and malformed payloads.
