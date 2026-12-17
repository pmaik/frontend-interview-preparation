# Next.js Basics

## 1. Interview-ready overview
Next.js is a React framework for building full-stack web applications. React provides the component model; Next.js adds routing, server rendering, static generation, server endpoints and production optimizations.

## 2. React vs Next.js
| React alone | Next.js |
|---|---|
| UI library | Application framework built on React |
| Routing requires a solution | File-based routing |
| Rendering architecture is your choice | Server and client rendering support |
| Build tooling chosen separately | Integrated build tooling |

## 3. Basic example (App Router)
```tsx
// app/page.tsx
export default function Home() {
  return <h1>Hello Next.js</h1>;
}
```
Create a project using `npx create-next-app@latest`. Run `npm run dev` locally; `npm run build` creates a production build.

## 4. Why use Next.js?
- Server-generated HTML can improve initial content visibility and crawlability.
- Route-based code splitting and image/font optimizations help performance.
- Server-side code can access private credentials without shipping them to browsers.
- Shared layouts and routing conventions simplify application structure.

Next.js does not automatically guarantee fast pages or high SEO rankings. Poor data fetching, large bundles and slow servers still cause problems.

## 5. Follow-up questions
**Is Next.js a replacement for React?** No, it uses React.

**Can we build a dashboard using Next.js?** Yes. Interactive components can run on the client while server components fetch initial data.

**Does Next.js always use SSR?** No. It supports static and dynamic rendering as well as client-side data fetching.

