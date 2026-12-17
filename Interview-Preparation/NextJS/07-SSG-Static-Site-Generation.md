# SSG — Static Site Generation

## 1. Interview-ready overview
SSG generates page output ahead of user requests, typically during the production build. The generated output can be served from a CDN without rendering the entire page for every request. It works well for content that changes infrequently.

## 2. Internal working
```text
Build -> Fetch data -> Generate static output -> Deploy
User request -> CDN/static server -> HTML -> Hydration if needed
```
The initial data reflects the generation time. A new build or regeneration is needed to update that static output.

## 3. Pages Router example
```tsx
export async function getStaticProps() {
  const res = await fetch('https://api.example.com/posts');
  if (!res.ok) throw new Error('Fetch failed');
  return { props: { posts: await res.json() } };
}
export default function Blog({ posts }) {
  return <ul>{posts.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```
For dynamic routes, getStaticPaths specifies paths to generate. Its fallback setting controls handling of paths not generated at build time.

## 4. App Router example
```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  return [{ slug: 'react' }, { slug: 'nextjs' }];
}
export default async function Post({ params }: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const res = await fetch(`https://api.example.com/posts/${slug}`, {
    cache: 'force-cache',
  });
  if (!res.ok) throw new Error('Fetch failed');
  const post = await res.json();
  return <h1>{post.title}</h1>;
}
```
In the conventional App Router model, this route can be statically generated when it does not use request-time APIs or other dynamic rendering triggers. generateStaticParams identifies paths; it does not by itself guarantee static rendering. Modern Cache Components configurations use additional caching conventions.

## 5. Advantages and disadvantages
| Advantages | Disadvantages |
|---|---|
| Fast cached delivery | Data may become stale |
| Low per-request server work | Large sites can have long builds |
| Good crawlability | Not suitable for request-specific HTML |
| CDN-friendly | Build may depend on upstream API availability |

## 6. Use cases
Documentation, marketing pages, blogs, portfolios and stable product descriptions. A static page can still include interactive Client Components and fetch live data in the browser. SSG does not mean the entire application is non-interactive.

## 7. Follow-up questions
**SSG vs SSR?** SSG renders ahead of requests; SSR renders at request time.

**Does SSG require a server?** Static export can run on static hosting, but not every statically rendered Next.js app supports static export; server-dependent features need a runtime.

**What if content changes frequently?** Consider ISR, on-demand revalidation or SSR depending on freshness requirements.

**What about millions of pages?** Avoid generating every path at build time; generate popular paths first and use supported on-demand generation or dynamic rendering for the rest.

