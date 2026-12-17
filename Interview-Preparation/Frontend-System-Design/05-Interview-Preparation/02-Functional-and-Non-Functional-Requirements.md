# Functional and Non-Functional Requirements

## 1. Overview

Functional requirements describe what users can do. Non-functional requirements describe how well the system must work and the constraints it must satisfy. Both influence architecture.

| Functional | Non-functional |
|---|---|
| Search products | Search results respond quickly |
| Upload a file | Uploads recover from network interruptions |
| View a dashboard | Charts remain responsive with large datasets |
| Sign in | Credentials and user data are protected |

## 2. Questions to ask

- Who uses the application? Is it public, authenticated or multi-tenant?
- What are the three most important user actions?
- What devices, browsers and accessibility requirements matter?
- How much data is displayed, and how frequently does it change?
- What happens offline or when an API fails?
- Are SEO, localization, permissions or collaboration required?
- Which features are explicitly out of scope?

## 3. Prioritize requirements

Separate must-have features from optional improvements. For a chat application, sending and receiving messages are core; reactions and rich previews may be later additions. Avoid designing every possible feature during a 45-minute interview.

## 4. Make quality requirements measurable

The following are illustrative targets to negotiate, not universal guarantees.

| Quality | Example target |
|---|---|
| Loading | LCP at or below 2.5 seconds at the 75th percentile |
| Responsiveness | INP at or below 200 ms at the 75th percentile |
| Stability | CLS at or below 0.1 at the 75th percentile |
| Accessibility | Keyboard support and WCAG 2.2 AA target |
| Reliability | Failed widgets can retry independently |
| Freshness | Monitoring data normally arrives within 5 seconds |
| Security | Server checks tenant access on every protected operation |

Measure real-user metrics by device and network where possible. Averages alone hide slow experiences. Agree on expected data volume and traffic before promising latency.

## 5. Example requirements

| System | Core functionality | Quality and constraints |
|---|---|---|
| Autocomplete | Suggestions, selection, keyboard navigation | Low latency, stale response protection, accessible combobox |
| Data table | Sort, filter, paginate, select | Large datasets, stable ordering, keyboard access |
| Dashboard | Charts, filters, refresh | Independent failure handling, aggregation, responsive rendering |
| Chat | Send, receive, history | Ordering, reconnect, deduplication, privacy |
| File upload | Select, progress, cancel, retry | Size limits, resumability if needed, server validation |
| Multi-step form | Navigate, validate, submit | Draft recovery, accessible errors, duplicate submission prevention |

## 6. Convert requirements into decisions

If a table contains 100,000 records, avoid downloading all records by default. Use server-side filtering and pagination. Add virtualization if the number of mounted rows is still large. If SEO is required for product pages, evaluate static or server rendering. If data must arrive immediately, evaluate SSE or WebSocket instead of frequent polling.

## 7. Ready-to-speak explanation

“I first identify the core user flows and clarify constraints such as data volume, freshness, device support and security. I separate must-have features from optional ones, then agree on measurable quality goals. This helps me choose an architecture based on requirements instead of choosing technologies first.”

## 8. Follow-up questions

**Is security functional or non-functional?** Security is often a quality constraint, but features such as login and role management are functional requirements.

**What if the interviewer gives no numbers?** State assumptions and explain how the design changes if those assumptions are wrong.

**Should every system use real-time updates?** No. Choose the simplest mechanism that meets freshness requirements.
