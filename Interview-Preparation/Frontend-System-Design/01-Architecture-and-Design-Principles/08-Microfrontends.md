# Microfrontends

## Overview
Microfrontends divide a frontend into independently owned applications or feature areas that are integrated into one user experience. The main benefit is team autonomy, not automatically faster rendering. A modular monolith is often simpler when teams can deploy together.

## 1. Architecture
```mermaid
flowchart TD
  S[Application shell] --> R[Reports frontend]
  S --> A[Admin frontend]
  S --> B[Billing frontend]
  R --> API[Backend APIs]
  A --> API
  B --> API
```
The shell typically owns navigation, shared layout and integration. Each feature team owns its routes, code, tests and release process. Backend authorization remains mandatory.

## 2. Integration approaches
| Approach | Benefit | Cost |
|---|---|---|
| Route-level apps | Simple ownership | Navigation may reload |
| Build-time packages | Type safety and simple runtime | Host rebuild for updates |
| Module Federation | Runtime remote loading | Version and availability risks |
| iframe | Stronger isolation | UX and communication complexity |
| Web components | Framework-neutral interface | Integration conventions needed |

## 3. Module Federation concept
```js
// Illustrative Webpack host configuration fragment
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { reports: 'reports@https://example.com/remoteEntry.js' },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } }
});
```
The remote exposes modules and the host loads them at runtime. Shared dependency versions must be compatible; singleton configuration alone does not guarantee compatibility. Remote assets execute with host-page privileges, so only load trusted deployments. Add error boundaries, fallbacks and rollback mechanisms.

## 4. Communication and shared state
Prefer URL parameters, explicit props and stable event contracts. Avoid sharing one mutable global store across all teams unless the coupling is intentional. Use a shared design system and consistent authentication contract. Cross-app events need documented payloads and lifecycle cleanup.

## 5. Practical migration
Start by identifying independent business domains and ownership. Extract one low-risk route, define contracts, monitor errors and performance, and keep rollback available. Do not split every small widget into a remote. Measure duplicated dependencies, request waterfalls and integration failures.

## Common follow-up questions
**Microfrontend vs monorepo?** Microfrontend describes application architecture; monorepo describes source repository organization. They can coexist.

**How do you share React?** Coordinate compatible versions and use the integration tool's shared dependency mechanism; test the deployed combination.

**What if a remote fails?** Show a scoped fallback, report the error, keep other routes usable and support rollback.

**When should you avoid microfrontends?** Small teams, tightly coupled features or no need for independent releases.
