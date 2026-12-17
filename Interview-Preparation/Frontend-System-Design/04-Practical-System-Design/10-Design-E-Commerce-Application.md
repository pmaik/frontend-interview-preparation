# Design E Commerce Application

## 1. Overview

Build a product discovery and checkout experience. In an interview, clarify the scope first and explain the data flow before discussing individual libraries.

## 2. Requirements

**Functional:** Search, filter, product details, cart, checkout and order confirmation.

**Non-functional:** Fast product pages, secure checkout, accurate price and stock, accessible forms.

## 3. Architecture and component hierarchy

AppShell → Catalog / ProductPage / Cart / Checkout; shared ProductCard and Price components.

```mermaid
flowchart TD
  U[User interaction] --> V[Feature components]
  V --> S[Local UI state]
  V --> Q[Query or mutation layer]
  Q --> A[Backend API]
  A --> D[(Persistent storage)]
  A --> Q
  Q --> V
```

Keep presentation separate from data fetching and domain transformations. The backend enforces permissions and validates writes.

## 4. State management

URL owns filters and sort; query cache owns products and stock; local state owns form drafts; server owns cart and order totals.

## 5. API design

GET /products?cursor=&sort=; GET /products/:id; PATCH /cart/items/:id; POST /orders with idempotency key.

These are proposed API contracts, not existing service endpoints. Return structured errors and validate permissions on the server.

## 6. Implementation example

```ts
const params = new URLSearchParams({ sort: "price", category: "books" });
const res = await fetch(`/api/products?${params}`);
if (!res.ok) throw new Error("Could not load products");
const products = await res.json();
```

This snippet illustrates one core operation; surrounding imports, state, types and error handling depend on the application.

## 7. Performance and scalability

Use static or revalidated product content where appropriate; fetch personalized cart separately. Responsive images, route splitting, cursor pagination and CDN caching for public assets.

## 8. Edge cases and reliability

Stock or price can change at checkout; server recalculates totals and asks user to confirm changes. Prevent duplicate orders with server-enforced idempotency. Use hosted payment UI; never trust client totals.

## 9. Design trade-offs

SSR/SSG helps public discovery; CSR is useful for interactive cart. Guest cart improves conversion but needs explicit merge rules at login.

## 10. Common follow-up questions

**Where should cart live?**

Server for authenticated users, local draft for guests if appropriate.

**How to avoid duplicate payment?**

Idempotency and authoritative payment status from backend.

## 11. Quick revision

Build a product discovery and checkout experience. URL owns filters and sort; query cache owns products and stock; local state owns form drafts; server owns cart and order totals. SSR/SSG helps public discovery; CSR is useful for interactive cart. Guest cart improves conversion but needs explicit merge rules at login.
