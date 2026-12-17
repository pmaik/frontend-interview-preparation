# Logging Monitoring and Observability

## Overview

Observability helps engineers understand what is happening in production and why. Logging records events, metrics summarize behavior, and traces connect operations across services.

## What to monitor

- JavaScript exceptions, unhandled promise rejections and failed chunk loads.
- API failure rates and latency by endpoint and release.
- Real-user Core Web Vitals, device class and route.
- Critical workflow success rates and deployment regressions.

```mermaid
flowchart LR
  B[Browser SDK] --> C[Telemetry collector]
  C --> M[Metrics and dashboards]
  C --> E[Error tracking]
  C --> T[Trace analysis]
  M --> A[Alerts]
```

## Implementation strategy

Use an error boundary for render failures and separate handling for asynchronous and event-handler failures. Attach release ID, route template and a request correlation ID when available. Upload source maps to a restricted error tracking service so minified stack traces can be decoded. Sample high-volume events, deduplicate repeated errors and avoid sending tokens, raw request bodies or personal information. Respect consent and retention requirements.

## Production debugging example

A report screen fails after a release. Check error rates by version, inspect a representative stack trace and correlate failed API calls with backend logs. Reproduce with a safe test account. Roll back or disable the affected feature if impact is high, then fix and monitor recovery.

## Interview follow-ups

**Logging vs monitoring?** Logs are individual events; monitoring uses signals and thresholds to detect problems.

**What is an SLO?** A measurable reliability objective, for example 99.9% successful report requests over a defined window.

**How do you avoid alert fatigue?** Alert on actionable user impact, use appropriate windows and group related errors.

**Does an error boundary catch every error?** No. It does not generally catch event handlers or arbitrary asynchronous callbacks.
