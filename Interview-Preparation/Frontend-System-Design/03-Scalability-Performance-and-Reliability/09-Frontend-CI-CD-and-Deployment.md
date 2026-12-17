# Frontend CI CD and Deployment

## Overview

CI continuously validates changes. Continuous delivery keeps validated software ready for release; continuous deployment automatically releases passing changes. Frontend deployment must account for browser caches, API compatibility and safe rollback.

## Pipeline

```mermaid
flowchart LR
  P[Pull request] --> C[Lint types tests]
  C --> B[Build and scan]
  B --> V[Preview and E2E]
  V --> D[Deploy immutable artifact]
  D --> M[Monitor or rollback]
```

```yaml
# Example GitHub Actions job; assumes npm lockfile and scripts exist.
name: frontend-ci
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test -- --runInBand
      - run: npm run build
```

This test command assumes Jest. Adapt it for other runners. For production, review action versions and pin trusted actions according to organizational policy.

## Deployment architecture

Use content-hashed JS/CSS with long immutable cache lifetimes; HTML should revalidate so users discover new assets. Keep older assets available during rollout to avoid chunk failures for open tabs. Deploy atomically or publish assets before switching HTML. Use feature flags and canary releases for risky changes. Keep backend contracts compatible with old clients. Never embed secrets in a frontend build. SSR applications additionally require a runtime deployment and health checks.

## Interview follow-ups

**How do you roll back?** Restore the previous immutable release and compatible configuration, then verify error and performance metrics. Database or API changes may require separate coordination.

**How do you optimize monorepo CI?** Run affected tasks using the dependency graph, cache deterministic outputs and parallelize independent jobs.

**Why does a user see a chunk loading error after deployment?** Old HTML or an open tab references a deleted asset. Retain previous assets and provide a controlled recovery path.
