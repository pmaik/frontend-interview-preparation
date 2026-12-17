# Layouts and Nested Routes

## 1. Interview-ready overview
A layout is shared UI that wraps pages and nested layouts. App Router preserves shared layouts during normal client-side navigation, which helps retain UI state and avoid unnecessary remounting.

## 2. Example
```text
app/
  layout.tsx
  dashboard/
    layout.tsx
    page.tsx
    reports/page.tsx
    settings/page.tsx
```
```tsx
// app/layout.tsx
export default function RootLayout({ children }: {
  children: React.ReactNode;
}) {
  return <html lang="en"><body>{children}</body></html>;
}

// app/dashboard/layout.tsx
export default function DashboardLayout({ children }: {
  children: React.ReactNode;
}) {
  return <div><aside>Sidebar</aside><main>{children}</main></div>;
}
```
The dashboard sidebar is shared across reports and settings. The root layout must include html and body.

## 3. Layout vs page vs template
| File | Purpose |
|---|---|
| layout.tsx | Shared UI, preserved across relevant navigation |
| page.tsx | Route-specific content |
| template.tsx | Similar wrapper but remounts when its segment key changes |
| loading.tsx | Suspense fallback for route content |

## 4. Practical design
Keep navigation and shared providers in the appropriate layout. Keep route-specific data and UI in pages. Put interactive state in a Client Component rather than converting the whole layout into client code.

## 5. Follow-up questions
**Can layouts be nested?** Yes, each route segment can define a layout.

**Does a layout never re-render?** No. Client components inside it can update from state or context; shared layout preservation is not a guarantee against all rendering.

**Why avoid reading changing query parameters in a server layout?** Shared layouts are not necessarily re-executed on navigation. Use page searchParams or a client hook where appropriate.

