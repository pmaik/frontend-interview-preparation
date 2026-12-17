# Semantic HTML

## Overview
Semantic HTML uses elements that describe the purpose of content rather than just its appearance. It makes pages easier to understand for developers, browsers, search engines and assistive technologies. Native semantic controls also provide built-in keyboard and accessibility behavior.

## 1. Common semantic elements
| Element | Purpose |
|---|---|
| header | Introductory content for a page or section |
| nav | Major navigation links |
| main | Dominant content of the document |
| article | Independently meaningful content |
| section | Thematic grouping, typically with a heading |
| aside | Tangentially related content |
| footer | Footer information for a page or section |
| figure / figcaption | Self-contained content and caption |

```html
<header><nav aria-label="Primary"><a href="/">Home</a></nav></header>
<main>
  <h1>Engineering blog</h1>
  <article>
    <h2>React performance</h2>
    <p>How to optimize rendering.</p>
  </article>
</main>
<footer>Copyright 2026</footer>
```
Use div and span when no more meaningful element fits. A section is not simply a replacement for every div.

## 2. Button vs link
```html
<button type="button">Open filters</button>
<a href="/settings">Settings</a>
```
A button performs an action; a link navigates. Native buttons support focus, Enter and Space activation. A clickable div does not automatically provide these behaviors. Adding role="button" alone is insufficient.

## 3. Accessibility and ARIA
Accessibility means making interfaces usable by people with different abilities. Prefer native HTML before adding ARIA. ARIA describes semantics to assistive technology but does not implement behavior.

```html
<button aria-expanded="false" aria-controls="filters">Filters</button>
<div id="filters" hidden>Filter options</div>
```
When opening the panel, update both the hidden state and aria-expanded. For icon-only buttons, provide an accessible name, such as aria-label="Close dialog". Decorative images should use alt=""; meaningful images need useful alternative text.

## 4. Headings and landmarks
Use headings to express document hierarchy, not font size. A clear primary h1 and logically nested h2/h3 headings help navigation. Use one visible main landmark for the primary content. Multiple nav landmarks should have distinct names when their purposes differ.

## 5. Practical React example
```jsx
function SearchForm({ onSearch }) {
  return (
    <form onSubmit={e => {
      e.preventDefault();
      onSearch(new FormData(e.currentTarget).get('query'));
    }}>
      <label htmlFor="query">Search</label>
      <input id="query" name="query" type="search" />
      <button type="submit">Go</button>
    </form>
  );
}
```
Native form submission supports keyboard interaction without manually handling key events. In reusable components, use unique IDs (for example React useId).

## 6. SEO vs accessibility
Semantic markup helps crawlers interpret content and assists screen-reader navigation. It does not guarantee higher search rankings. Accessibility also requires focus management, contrast, keyboard support and meaningful labels.

## Important Points to Remember
- Do not nest interactive controls inside buttons or links.
- Avoid positive tabindex values; tabindex="0" follows normal focus order and -1 permits programmatic focus.
- Use tables for tabular data, not page layouts; provide appropriate header cells.
- Test with keyboard navigation and accessibility tools, not just visual inspection.

## Common Follow-up Questions
**Article vs section?** Article is independently meaningful; section groups related content within a document.

**Does ARIA replace semantic HTML?** No. Native elements usually provide both semantics and behavior.

**How would you make a modal accessible?** Give it an accessible name, manage focus, prevent background interaction, support Escape and restore focus on close. Native dialog with showModal helps.

**Does display:none hide content from screen readers?** Generally yes; visually hidden CSS can preserve accessible content when needed.
