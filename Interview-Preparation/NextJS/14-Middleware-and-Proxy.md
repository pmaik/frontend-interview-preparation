# Middleware and Proxy

**Interview priority: Medium**

## 1. Interview-ready overview

Middleware (called Proxy starting in Next.js 16) runs before the matched request completes. It can redirect, rewrite or modify request and response headers. Common uses include locale routing and lightweight authentication checks.

## 2. Example

``` ts
// proxy.ts (Next.js 16)
import { NextRequest, NextResponse } from 'next/server';

export function proxy(request: NextRequest) {
  const session = request.cookies.get('session');
  if (!session) {
    return NextResponse.redirect(new URL('/login', request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*'],
};
```

In older versions, use `middleware.ts` and export `middleware` instead. This example checks only cookie presence; it does not verify a session or authorize access. Secure checks must also happen near the protected data or mutation.

## 3. Redirect vs rewrite

  -----------------------------------------------------------------------------
  Redirect                              Rewrite
  ------------------------------------- ---------------------------------------
  Browser navigates to another URL      Internally serves another destination

  Address bar changes                   Address bar stays the same

  Useful for login and canonical URLs   Useful for routing and migrations
  -----------------------------------------------------------------------------

``` ts
return NextResponse.rewrite(new URL('/internal-page', request.url));
```

## 4. Important considerations

Use a matcher to avoid unnecessary execution on unrelated routes. Keep logic lightweight; avoid slow database calls on every navigation. Do not treat Proxy as the only security boundary. Runtime support differs by version: older Middleware commonly uses Edge Runtime, while Next.js 16 Proxy uses Node.js runtime.

## 5. Common interview questions

**Does Proxy run for every request?** Only matching requests, subject to framework routing behavior.

**Can it protect a dashboard?** It can redirect unauthenticated users early, but the actual data layer and APIs must verify identity and permissions.

**Is Proxy the same as an API Route?** No. Proxy intercepts requests; a Route Handler implements an HTTP endpoint.

**Why use a rewrite?** To serve a different internal route without changing the visible URL.
