# Frontend Security

## Overview

Frontend security protects user data and prevents untrusted content or requests from gaining unintended privileges. The browser is not a trusted security boundary: enforce authorization and validation on the server.

| Risk | Prevention |
|---|---|
| XSS | Escape output, sanitize necessary HTML, CSP |
| CSRF | SameSite cookies, CSRF tokens, origin checks |
| Broken access control | Server-side resource and tenant authorization |
| Token theft | Secure HttpOnly cookies where appropriate, short token lifetime |
| Clickjacking | CSP frame-ancestors |
| Dependency vulnerabilities | Lockfiles, audits, reviewed updates |

## XSS and CSRF

XSS runs attacker-controlled script in the application origin. React escapes ordinary text interpolation, but unsafe HTML insertion, URL handling and third-party scripts still require care. CSRF tricks a browser into sending an authenticated request, commonly when cookies are automatically attached. CORS controls browser cross-origin access; it is not authentication or a complete CSRF defense.

```tsx
// Render untrusted content as text, not raw HTML.
function Comment({ text }: { text: string }) {
  return <p>{text}</p>;
}
```

If rich HTML is required, use a maintained sanitizer with a restrictive policy. Do not build a sanitizer using regex.

## Authentication architecture

Use HTTPS. A server-managed session cookie can be HttpOnly, Secure and appropriately SameSite; add CSRF protection for state-changing requests. HttpOnly prevents JavaScript from reading the cookie but does not stop injected scripts from making authenticated requests. If using bearer tokens, minimize exposure and avoid long-lived tokens in localStorage. Never ship API secrets in frontend environment variables.

```mermaid
flowchart LR
  U[Browser] -->|HTTPS session cookie| A[API]
  A --> B[Authenticate session]
  B --> C[Authorize resource access]
  C --> D[Validate input and execute]
```

## Interview follow-ups

**Is hiding an admin button sufficient?** No. Users can call the API directly; enforce permissions on the server.

**Does TypeScript validate API input?** No. Types are erased at runtime. Validate untrusted data with runtime schemas and server checks.

**What is CSP?** A browser policy restricting resource sources and script execution. Use nonces or hashes where appropriate; CSP is defense in depth, not a substitute for safe rendering.

**How do you secure a multi-tenant dashboard?** Authorize every resource by tenant on the server, isolate caches, clear private state on logout and avoid logging secrets.
