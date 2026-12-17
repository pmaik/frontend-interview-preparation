# Project Folder Structure

## Overview
A folder structure should help developers find related code and understand ownership. For a large React application, feature-based organization usually scales better than placing every component or hook in a single global folder.

## 1. Example structure
```text
src/
  app/              # routing, providers, app setup
  pages/            # route composition
  features/
    reports/
      components/
      hooks/
      api/
      model/
      index.ts
    auth/
      components/
      api/
      index.ts
  shared/
    ui/
    api/
    utils/
  assets/
```
Tests can live beside the code they test. In Next.js, use its required routing conventions and place feature modules outside or alongside the route tree as appropriate.

## 2. Public interfaces
```ts
// features/reports/index.ts
export { ReportPanel } from './components/ReportPanel';
export type { ReportFilter } from './model/types';
```
Other features import from the public entry point rather than internal files. Avoid giant barrel files that accidentally introduce cycles or unwanted dependencies.

## 3. Feature vs shared
A generic Button belongs in shared UI. A RevenueChart belongs in reports until a genuinely reusable abstraction emerges. Avoid moving code to shared simply because it might be reused someday.

| Layer-based | Feature-based |
|---|---|
| Easy for small projects | Related code stays together |
| Global folders grow large | Clearer feature ownership |
| Changes span folders | Shared boundaries need discipline |

## Common follow-up questions
**Where do API calls belong?** Feature API modules use a shared transport client; components consume hooks or services.

**How do you enforce structure?** Use lint import restrictions, documented conventions and code review.

**Should every feature have all folders?** No. Create folders when needed, not as empty boilerplate.
