# Cookies

## Overview
Cookies are small pieces of data stored by the browser and sent automatically with matching HTTP requests. They are commonly used for sessions and preferences.

## Server response example
```http
Set-Cookie: session=opaque-id; Path=/; Secure; HttpOnly; SameSite=Lax
```
| Attribute | Purpose |
|---|---|
| HttpOnly | Prevents JavaScript from reading cookie |
| Secure | Restricts transmission to secure contexts (localhost exceptions exist) |
| SameSite | Controls cross-site sending |
| Domain | Controls eligible hosts; omit for host-only |
| Path | Controls matching request paths, not a security boundary |
| Max-Age / Expires | Controls lifetime |

## SameSite
Strict restricts cross-site sending most strongly. Lax permits certain top-level safe navigations. None permits cross-site sending and requires Secure; browser third-party cookie policies may still block it.

## Authentication and security
HttpOnly helps prevent token theft via JavaScript, but XSS can still perform authenticated actions. CSRF occurs when a malicious site causes a browser to send authenticated requests. Use suitable SameSite settings, CSRF tokens and origin checks.

```js
// Non-sensitive preference only
 document.cookie = 'theme=dark; Path=/; SameSite=Lax; Secure';
```
## Fetch credentials
For cross-origin cookie requests, use credentials: 'include' and compatible server CORS headers. Cookie policy still applies.

## Follow-up Questions
**Cookies vs localStorage?** Cookies can accompany requests automatically; localStorage does not.

**Can JavaScript set HttpOnly?** No, it must be set through HTTP response headers.

**Does deleting a cookie log out securely?** The server should also invalidate the session where appropriate.
