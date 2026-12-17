# Monorepo vs Multirepo

## Overview
A monorepo stores multiple applications and packages in one version-controlled repository. A multirepo uses separate repositories. This choice concerns code organization and collaboration; it does not determine whether applications deploy together.

## 1. Example structure
```text
workspace/
  apps/
    admin/
    seller/
    customer/
  packages/
    ui/
    api-client/
    config/
  package.json
  pnpm-workspace.yaml
```
```yaml
# pnpm-workspace.yaml
packages:
  - 'apps/*'
  - 'packages/*'
```
Applications consume shared packages through explicit dependencies. For example, a package can declare `"@company/ui": "workspace:*"` in its package.json. The workspace protocol ensures the local package is used by pnpm.

## 2. Tooling
pnpm workspaces manage local package dependencies. Nx and Turborepo can orchestrate tasks and cache outputs. A dependency graph helps identify which applications are affected by changes. Cache keys must include relevant inputs, environment and dependency versions to avoid incorrect reuse.

## 3. Comparison
| Aspect | Monorepo | Multirepo |
|---|---|---|
| Shared changes | Atomic commits possible | Coordinate package releases |
| Code reuse | Local workspace packages | Published packages |
| Access control | Often repository-wide | Easier repo-level isolation |
| CI | Needs affected builds and caching | Independent pipelines |
| Ownership | CODEOWNERS and boundaries | Repository ownership |
| Deployment | Can be independent | Usually independent |

## 4. Practical dashboard migration
For three dashboards with duplicated UI, identify stable common components and API utilities. Create workspace packages, migrate one dashboard first, preserve existing routing and deployment behavior, then migrate the others. Keep domain-specific code inside each app. Measure actual duplication, build duration and delivery time rather than assuming improvements.

## 5. Common risks
Avoid a shared package that imports application code. Enforce dependency direction and package public interfaces. Do not run every build on every commit if affected builds are reliable. Coordinate breaking changes for independently deployed apps even when code changes are atomic.

## Common follow-up questions
**Does monorepo mean one deployment?** No. Each app can have its own pipeline and release schedule.

**How do you speed up CI?** Use dependency-aware affected tasks, parallel execution and correctly configured build caching.

**Monorepo vs monolith?** A monorepo is a repository strategy; a monolith is an application or deployment architecture.

**When choose multirepo?** Strong access isolation, unrelated products or independently governed teams may justify separate repositories.
