# Pages Router vs App Router

## 1. Interview-ready overview
Next.js has two routing systems. Pages Router uses the `pages/` directory and traditional page-level data fetching. App Router uses `app/`, nested layouts and React Server Components by default.

## 2. Comparison
| Feature | Pages Router | App Router |
|---|---|---|
| Home route | pages/index.tsx | app/page.tsx |
| Dynamic route | pages/posts/[id].tsx | app/posts/[id]/page.tsx |
| Shared layout | _app or custom layout | layout.tsx |
| Server data | getServerSideProps | Async Server Components |
| Static data | getStaticProps | Static rendering and explicit caching |
| API endpoints | pages/api | route.ts |
| Loading UI | Manually managed | loading.tsx and Suspense |
| Component model | Traditional React pages | Server Components by default |

## 3. Example
```tsx
// pages/index.tsx
export default function Home() {
  return <h1>Home</h1>;
}

// app/page.tsx
export default async function Home() {
  const posts = await getPosts();
  return <div>{posts.length} posts</div>;
}
```
`getPosts` represents a server-side data access function.

## 4. Important points
App Router is generally preferred for new projects. Pages Router remains useful in existing applications. Both can coexist during migration, but cannot define the same URL. App Router does not support getStaticProps or getServerSideProps. Server Components and SSR are different concepts: a Server Component can be rendered statically or dynamically.

## 5. Follow-up questions
**Do App Router components need use client everywhere?** No, only client entry points that need browser APIs, state or event handlers.

**Should we migrate an existing application immediately?** Not necessarily. Consider dependencies, testing, caching behavior and migration cost. Migrate routes incrementally when beneficial.

