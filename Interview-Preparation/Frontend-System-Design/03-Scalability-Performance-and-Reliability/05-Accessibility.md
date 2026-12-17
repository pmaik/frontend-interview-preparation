# Accessibility

## Overview

Accessibility means people with different abilities can use the application, including keyboard and screen reader users. Aim for WCAG 2.2 AA where applicable and test actual user flows.

## Architecture decisions

- Prefer native semantic elements: button, input, label, headings and landmarks.
- Build keyboard navigation, visible focus and accessible names into shared components.
- Ensure sufficient contrast, responsive zoom and reduced-motion support.
- Announce meaningful asynchronous status changes without overwhelming screen readers.
- Test keyboard-only flows, screen readers and automated accessibility checks.

```tsx
function Search({ onSearch }: { onSearch: (q: string) => void }) {
  return <form onSubmit={e => {
    e.preventDefault();
    onSearch(String(new FormData(e.currentTarget).get('q')));
  }}>
    <label htmlFor="q">Search reports</label>
    <input id="q" name="q" />
    <button type="submit">Search</button>
  </form>;
}
```

## Complex components

A modal needs an accessible name, initial focus, focus containment, Escape handling where appropriate, and focus restoration. Use a tested dialog primitive. A virtualized table may hide rows from assistive technology; provide meaningful row counts, keyboard navigation and an accessible alternative where needed. Charts should have text summaries or accessible data tables, not color-only meaning.

## Interview follow-ups

**ARIA or semantic HTML?** Prefer native HTML; ARIA adds semantics but does not automatically implement keyboard behavior.

**Can automated tests guarantee accessibility?** No. Manual keyboard and screen reader testing is necessary.

**How do you scale accessibility?** Make it part of design system acceptance criteria, component tests and release reviews.
