# Preload, Prefetch and Preconnect

## Overview
Resource hints help browsers discover important resources earlier or prepare for future requests. They are useful when normal discovery happens too late, but excessive hints compete with critical resources.

## 1. Preload
Preload requests a resource needed for the current page early. It does not execute a script or apply a stylesheet by itself.
```html
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/hero.webp" as="image">
```
Match the eventual request's URL, destination and credentials mode to avoid duplicate downloads. Fonts typically require crossorigin even for same-origin preload. Preload is useful for late-discovered LCP images or critical fonts, not every asset.

## 2. Prefetch
```html
<link rel="prefetch" href="/reports.js" as="script">
```
Prefetch is a speculative hint for a resource likely to be needed later. Browsers may ignore it depending on network, cache and policy. Use it for likely next navigation, not essential current-page resources.

## 3. Preconnect and DNS prefetch
```html
<link rel="preconnect" href="https://cdn.example.com" crossorigin>
<link rel="dns-prefetch" href="https://cdn.example.com">
```
Preconnect can establish DNS, transport and TLS connections in advance. DNS prefetch only resolves the hostname. Limit preconnect to a few important origins because unused connections consume resources.

## 4. modulepreload and fetchpriority
```html
<link rel="modulepreload" href="/app.js">
<img src="/hero.webp" fetchpriority="high" alt="Product overview">
```
modulepreload prepares an ES module for later execution, including fetching and parsing/compiling it. fetchpriority is a relative priority hint for supported resources; it does not force a particular scheduling order.

## Comparison
| Hint | Typical purpose |
|---|---|
| preload | Critical current-page resource |
| prefetch | Likely future resource |
| preconnect | Early connection setup |
| dns-prefetch | Early DNS lookup |
| modulepreload | Prepare an ES module |

## Practical scenario
If a hero image is discovered only after CSS downloads, expose it in initial HTML where possible or preload it. Check the Network waterfall to confirm discovery happens earlier and that other critical resources are not delayed.

## Common Follow-up Questions
**Does preload execute JavaScript?** No.

**Can prefetch guarantee a cached response?** No, it is speculative.

**Should I preload every font?** No, prioritize fonts needed for the initial viewport.
