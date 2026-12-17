# Frontend Architecture

## Overview
Frontend architecture defines the boundaries between UI, business logic, state, data access and infrastructure. Its purpose is to make features easier to develop, test and change without breaking unrelated features.

## 1. Common layers
```mermaid
flowchart TD
  P[Pages and routes] --> F[Feature modules]
  F --> UI[Shared UI]
  F --> H[Feature hooks and domain logic]
  H --> API[API services]
  API --> B[Backend]
```
Pages coordinate features. Feature modules own domain-specific behavior. Shared UI should not depend on a specific business feature. API services handle transport details. Domain functions implement calculations and transformations.

## 2. Architecture approaches
| Approach | Suitable for | Trade-off |
|---|---|---|
| Layer-based | Small applications | Feature changes span folders |
| Feature-based | Growing product teams | Requires clear shared boundaries |
| Modular monolith | Large single deployment | Modules must remain independent |
| Microfrontends | Autonomous teams | Integration and runtime complexity |

## 3. Practical example
```tsx
function ReportsPage() {
  const [filters, setFilters] = useState(initialFilters);
  const report = useReport(filters);
  return <ReportView filters={filters} onChange={setFilters}
    rows={report.data ?? []} loading={report.isPending}
    error={report.error} />;
}
```
The page coordinates state; the hook handles fetching; the view renders data. The hook can use TanStack Query or RTK Query without exposing transport details to every component. Imports and supporting definitions are omitted in this illustrative example.

## 4. Cross-cutting concerns
Centralize authentication transport, error reporting and design tokens where appropriate. Keep feature-specific validation and transformations inside the feature. Avoid a single global store containing every input, modal and API response. Define dependency direction and enforce it with lint rules.

## 5. Evolving a large application
Start with feature boundaries, identify duplicate components, extract stable shared primitives and migrate incrementally. Use adapters when replacing an API or legacy module. Measure build time, bundle size and production errors before and after changes. A rewrite is rarely the first solution.

## Common follow-up questions
**How would you structure a large React application?** Feature modules with public interfaces, shared UI and infrastructure, route-level boundaries and clear ownership.

**How do you prevent circular dependencies?** Enforce import direction; shared modules cannot import features. Move genuinely shared contracts to a lower-level module.

**Where should business logic live?** Pure domain functions or feature services for testable rules, hooks for React-specific coordination, backend for trusted rules.

## Remember
Architecture is about boundaries and ownership, not merely folder names. Choose the simplest architecture that meets team and product needs.
