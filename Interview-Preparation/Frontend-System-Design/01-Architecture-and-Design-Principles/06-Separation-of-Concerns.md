# Separation of Concerns

## Overview
Separation of concerns means organizing code so each part has a clear responsibility. UI rendering, business calculations, network requests and persistence should not be tightly mixed. This improves testability and makes changes safer.

## 1. Example: revenue estimation
```ts
// domain/revenue.ts
export function estimateRevenue(impressions: number, cpm: number) {
  return impressions * cpm / 1000;
}
```
```tsx
function RevenueEstimate({ impressions, cpm }: { impressions: number; cpm: number }) {
  return <output>{estimateRevenue(impressions, cpm).toFixed(2)}</output>;
}
```
The calculation is a pure function, independently testable. The component displays the result. The backend must still validate authoritative deal terms; client estimates are not trusted financial records.

## 2. Responsibility boundaries
| Concern | Location |
|---|---|
| Display and interaction | Components |
| React state coordination | Hooks |
| Business transformations | Domain functions |
| HTTP transport | API client |
| Persistent rules and permissions | Backend |

## 3. Avoid overengineering
A small local input does not need a service, repository and custom hook. Keep related code together until responsibilities become complex or independently reusable. Separation is about reasons to change, not maximizing file count.

## Common follow-up questions
**How does this differ from single responsibility?** Single responsibility focuses on one reason for a module to change; separation of concerns is the broader organization of distinct concerns.

**Should all logic be removed from components?** No. Simple display logic belongs in components; complex reusable domain logic benefits from extraction.

**How does this improve testing?** Pure functions can be tested without rendering, and UI tests can focus on user behavior.
