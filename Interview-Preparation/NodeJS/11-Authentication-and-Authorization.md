# Authentication and Authorization

## Overview

Authentication verifies who a user is. Authorization checks what that user is allowed to do.

## Typical login flow

1. Frontend sends credentials over HTTPS.
2. Backend finds the user and verifies a password hash using a suitable password hashing library (Argon2id or bcrypt).
3. Backend creates a session or issues a signed access token.
4. Subsequent requests carry the session cookie or access token.
5. Backend verifies identity and checks permissions for each protected resource.

| Session | JWT access token |
|---|---|
| Server stores session state | Token carries signed claims |
| Easy central revocation | Revocation may require extra state or short expiry |
| Usually cookie-based | Can be sent in Authorization header or cookie |

```js
// Illustrative Express middleware; verifyAccessToken is application-specific
async function authenticate(req, res, next) {
  const [scheme, token] = (req.headers.authorization || '').split(' ');
  if (scheme !== 'Bearer' || !token) return res.sendStatus(401);
  try {
    req.user = await verifyAccessToken(token);
  } catch {
    return res.sendStatus(401);
  }
  next();
}
```

Token verification must check signature, allowed algorithm, expiration, issuer and audience as appropriate. JWT payloads are usually readable, not encrypted. Never put passwords inside tokens.

## Security basics

Use Secure, HttpOnly and appropriate SameSite settings for session cookies; protect cookie-authenticated state-changing requests against CSRF. Avoid storing long-lived sensitive tokens in localStorage because XSS can read them. Enforce resource ownership on the server; hiding a button is not authorization.

## Interview questions

**401 vs 403?** Missing/invalid authentication versus authenticated but insufficient permission.

**Hashing vs encryption?** Hashing is one-way; encryption is reversible with a key. Passwords should be hashed with a password-specific algorithm.

**OAuth vs JWT?** OAuth is an authorization framework; JWT is a token format. OpenID Connect adds identity functionality to OAuth.
