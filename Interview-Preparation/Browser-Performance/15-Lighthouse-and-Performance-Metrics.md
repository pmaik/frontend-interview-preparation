# Lighthouse and Performance Metrics

## Overview
Lighthouse is an automated lab auditing tool that measures a page under controlled conditions and provides performance, accessibility, best-practices and SEO diagnostics. It is useful for finding problems and tracking regressions, but a score is not a substitute for real-user measurements.

## 1. Important metrics
| Metric | Meaning |
|---|---|
| FCP | First contentful paint |
| LCP | Largest contentful paint |
| CLS | Unexpected layout shifts |
| TBT | Sum of blocking portions of long tasks between FCP and TTI in the standard lab definition |
| Speed Index | How quickly visible content appears |
| INP | Interaction responsiveness over the page visit; primarily a field metric |

Core Web Vitals are LCP, INP and CLS. Good field thresholds at the 75th percentile are LCP <= 2.5 s, INP <= 200 ms and CLS <= 0.1. TBT is a useful lab diagnostic for responsiveness but is not equivalent to INP.

## 2. Lab vs field data
Lab data uses controlled test conditions and is reproducible enough for debugging. Field data measures actual user experiences across devices, networks and interactions. Chrome UX Report (CrUX) provides aggregated eligible Chrome user data; real-user monitoring can collect application-specific metrics.

## 3. Running an audit
Use Chrome DevTools Lighthouse or the Lighthouse CLI. Test a production build, choose a device profile, run multiple times and compare representative results. PageSpeed Insights may show both Lighthouse lab data and CrUX field data when available.

## 4. Interpret findings
- Poor LCP: inspect TTFB, resource discovery, download and render delay.
- High TBT: inspect long JavaScript tasks and expensive initialization.
- High CLS: reserve image dimensions and avoid unexpected insertion above content.
- Poor field INP: inspect actual interactions using real-user monitoring and reproduce them in DevTools.

## 5. CI and monitoring
Use Lighthouse CI to track lab regressions with budgets. Track real-user metrics by route, device and release where privacy and sample size allow. Avoid optimizing only the score while ignoring actual usability.

## Common Follow-up Questions
**Why does Lighthouse vary between runs?** CPU, network, server response and background activity vary.

**Does a score of 100 guarantee good UX?** No. A lab run cannot represent every interaction or user.

**Why is field INP poor when TBT is good?** Expensive interactions may happen after the initial load measured by the lab audit.
