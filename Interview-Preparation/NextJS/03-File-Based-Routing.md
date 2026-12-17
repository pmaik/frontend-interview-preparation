# File-Based Routing

## 1. Interview-ready overview
Next.js maps files and folders to URL routes, so we do not need to manually register each route with React Router.

## 2. App Router structure
```text
app/
  layout.tsx
  page.tsx
  products/
    page.tsx
    [id]/page.tsx
  docs/[...slug]/page.tsx
  (marketing)/about/page.tsx
```
| File | URL |
|---|---|
| app/page.tsx | / |
| app/products/page.tsx | /products |
| app/products/[id]/page.tsx | /products/123 |
| app/docs/[...slug]/page.tsx | /docs/react/hooks |
| app/(marketing)/about/page.tsx | /about |

## 3. Dynamic routes
```tsx
// app/products/[id]/page.tsx
export default async function Product({ params }: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  return <h1>Product {id}</h1>;
}
```
This uses the modern asynchronous params API (Next.js 15+). Older versions used synchronous params.

## 4. Navigation
```tsx
import Link from 'next/link';
export default function Menu() {
  return <Link href="/products">Products</Link>;
}
```
For programmatic navigation in an App Router Client Component, use `useRouter` from `next/navigation`. Link supports client-side navigation and eligible route prefetching.

## 5. Special files
`page.tsx` exposes a UI route, `layout.tsx` wraps routes, `loading.tsx` supplies loading UI, `error.tsx` handles segment errors, and `route.ts` defines HTTP handlers.

## 6. Follow-up questions
**What is a catch-all route?** `[...slug]` matches one or more segments; `[[...slug]]` also matches zero segments.

**Do route groups affect URLs?** No. Parenthesized folders organize routes without adding a URL segment.

