# Design Autocomplete Search

## 1. Overview

In an interview, clarify the scope first. Design the frontend and its API contracts, not the entire backend. Explain the simplest workable solution before adding scale optimizations.

## 2. Requirements

**Functional:** Search suggestions while typing, keyboard selection, loading and empty states.

**Non-functional:** Fast feedback, accessible interaction, bounded request rate.

Ask about expected data volume, supported devices, latency targets, offline requirements and permissions before choosing the architecture.

## 3. High-level architecture

SearchInput → suggestion hook → query cache → search API; SuggestionList and StatusMessage consume hook state.

```mermaid
flowchart TD
  A[User interaction] --> B[Feature components]
  B --> C[Feature hooks and state]
  C --> D[API client and query cache]
  D --> E[Backend services]
  E --> D
  D --> C
  C --> B
```

Keep rendering components separate from network logic. The feature hook coordinates requests and exposes data, status and actions. The backend remains authoritative for permissions and persisted data.

## 4. State management

Local input, highlighted index and open state; server cache keyed by normalized query and locale.

Avoid copying server data into unrelated global stores. Derive display values when possible.

## 5. API design

GET /suggestions?q=react&limit=10 → {items:[{id,label}]}

Use explicit loading, success, empty and error states. Validate inputs on the server and return consistent error responses.

## 6. Implementation example

```js
useEffect(() => {
  if (query.trim().length < 2) { setItems([]); return; }
  const controller = new AbortController();
  const timer = setTimeout(async () => {
    try {
      const res = await fetch(`/suggestions?q=${encodeURIComponent(query)}`, {signal: controller.signal});
      if (!res.ok) throw new Error('Search failed');
      const data = await res.json();
      if (!controller.signal.aborted) setItems(data.items);
    } catch (e) { if (!controller.signal.aborted) setError(e); }
  }, 250);
  return () => { clearTimeout(timer); controller.abort(); };
}, [query]);
```

This is a focused illustrative snippet, not a complete application. Feature-specific helpers and imports are omitted.

## 7. Performance and scalability

Debounce requests by 250 ms; cache popular queries with a short TTL; limit results; keep typing urgent. Clear or label stale results when the query changes.

Measure before optimizing: use network waterfalls, React Profiler and browser performance traces to identify the actual bottleneck.

## 8. Edge cases and reliability

Out-of-order responses, IME composition, empty query, slow network, Escape and arrow keys. Use combobox/listbox semantics, aria-expanded and aria-activedescendant.

Test the happy path, slow network, failures and repeated interactions. Include keyboard and accessibility checks.

## 9. Design trade-offs

Debounce reduces requests but adds delay; throttling gives periodic results. Client filtering is fine for small static lists; server search scales to large datasets.

## 10. Common interview follow-ups

Why not useDeferredValue instead of debounce? It prioritizes rendering, not network request frequency. How do you avoid races? Abort old requests and reject stale responses.

## 11. Quick revision

Start with requirements → component hierarchy → state ownership → API contracts → performance → failure handling → trade-offs. Explain why each choice fits the expected scale rather than naming libraries without justification.
