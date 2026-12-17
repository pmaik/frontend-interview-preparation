# API Routes and Route Handlers

**Interview priority: High**

## 1. Interview-ready overview

Next.js can expose server-side HTTP endpoints. Pages Router uses API Routes under `pages/api`; App Router uses Route Handlers in `route.ts` or `route.js`. They are useful for backend-for-frontend APIs, webhooks, authentication callbacks and server-side integrations.

## 2. App Router example

``` ts
// app/api/products/route.ts
import { getProducts, createProduct } from '@/lib/products';

export async function GET() {
  return Response.json(await getProducts());
}

export async function POST(request: Request) {
  let body;
  try {
    body = await request.json();
  } catch {
    return Response.json({ error: 'Invalid JSON' }, { status: 400 });
  }
  if (typeof body?.name !== 'string' || !body.name.trim()) {
    return Response.json({ error: 'Name is required' }, { status: 400 });
  }
  const product = await createProduct(body.name);
  return Response.json(product, { status: 201 });
}
```

This is a simplified example. A production mutation also requires authentication, authorization, full schema validation and appropriate error handling.

## 3. Pages Router example

``` ts
// pages/api/health.ts
import type { NextApiRequest, NextApiResponse } from 'next';

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method !== 'GET') {
    res.setHeader('Allow', 'GET');
    return res.status(405).end();
  }
  return res.status(200).json({ status: 'ok' });
}
```

## 4. Comparison

  Pages API Routes                   App Route Handlers
  ---------------------------------- ---------------------------
  pages/api                          app/.../route.ts
  Default handler                    Named HTTP method exports
  NextApiRequest / NextApiResponse   Web Request / Response
  Manual method dispatch             Framework method dispatch

Route Handlers support GET, POST, PUT, PATCH, DELETE, HEAD and OPTIONS. A page and route handler cannot occupy the same route segment. GET caching defaults vary by version; modern Next.js does not cache GET handlers by default.

## 5. Route Handlers vs Server Actions

Route Handlers expose HTTP endpoints suitable for external consumers. Server Actions are server functions integrated with React mutations and forms. Both need authorization and input validation. Neither is automatically secure simply because it runs on the server.

## 6. Common interview questions

**Can Next.js replace Express?** For many web application APIs, yes. A separate backend may be better for independent services, long-running jobs or infrastructure-specific requirements.

**Can secrets be used here?** Yes, server-only environment variables can be used; never return them in responses or expose them through public environment variables.

**Should a Server Component call its own API?** Usually use a shared server-side function directly instead.

**How do you secure a mutation?** Validate input, authenticate, authorize access to the resource, consider CSRF for cookie-based authentication, rate-limit when appropriate and avoid leaking internal errors.
