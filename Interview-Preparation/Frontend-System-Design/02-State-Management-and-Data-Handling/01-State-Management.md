# State Management

## Overview
State management is the way an application stores, updates and shares information. A scalable design gives each piece of state one clear owner and avoids storing the same information in multiple places.

## Types of state
| Type | Example | Suitable solution |
|---|---|---|
| Local UI | Modal visibility | useState |
| Complex local | Multi-step form | useReducer |
| Shared client | Theme, selected workspace | Context, Redux Toolkit, Zustand |
| Server | Reports, users | RTK Query, TanStack Query |
| URL | Search, page, filters | URLSearchParams, router |
| Derived | Filtered rows | Calculate from existing state |

## Architecture
```mermaid
flowchart TD
 UI[Feature components] --> Local[Local UI state]
 UI --> Store[Shared client store]
 UI --> Query[Server state cache]
 UI --> URL[URL state]
 Query --> API[API layer]
```
Start with local state. Lift it only to the nearest common owner. Use a shared store when distant features need coordinated updates. Keep remote data in a query cache instead of copying it into Redux slices.

## Example: analytics dashboard
The URL owns date range and report ID; the query cache owns report results; local state owns whether a chart settings modal is open. A shared store can own cross-widget editing state. The total revenue is derived from report data.

```tsx
const [isOpen, setIsOpen] = useState(false);
const [params, setParams] = useSearchParams();
const reportId = params.get('report') ?? 'default';
const { data } = useQuery({
  queryKey: ['report', reportId],
  queryFn: () => fetchReport(reportId),
});
const total = data?.rows.reduce((sum, row) => sum + row.revenue, 0) ?? 0;
```

## Design trade-offs
Context is convenient for relatively stable shared values but consumers update when their context value changes. Redux Toolkit offers predictable updates, selectors and debugging; it adds structure that small apps may not need. Zustand offers a lightweight external store with selectors. Neither replaces a server cache automatically.

Avoid globalizing every input, storing derived values, mutating state directly or persisting sensitive data unnecessarily. Normalize shared relational entities when independent updates are frequent; do not normalize every query response by default.

## Follow-up questions
- **When would you use Redux?** When multiple features share complex client state and predictable updates and debugging are valuable.
- **How do you prevent unnecessary renders?** Colocate state, subscribe to narrow selectors, split contexts and measure before memoizing.
- **How do you preserve filters on refresh?** Store shareable filters in the URL; use local storage only for appropriate persistent preferences.
- **How would you migrate an oversized store?** Identify state ownership, move remote data to query caches and move feature-specific state closer to its consumers incrementally.
