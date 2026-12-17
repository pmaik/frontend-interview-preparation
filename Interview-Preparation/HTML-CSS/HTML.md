# HTML

## Overview
HTML (HyperText Markup Language) defines the structure and meaning of web content. The browser parses HTML into the DOM, which JavaScript can manipulate and CSS can style. HTML is a markup language, not a programming language.

## 1. Document structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dashboard</title>
  <link rel="stylesheet" href="styles.css">
  <script src="app.js" defer></script>
</head>
<body><main><h1>Dashboard</h1></main></body>
</html>
```
The doctype selects standards mode. The viewport declaration supports responsive layouts. The language attribute helps assistive technology pronounce content correctly.

## 2. Elements and attributes
An element represents content or structure; attributes provide additional information. Void elements such as `img`, `input` and `br` do not have closing tags. Boolean attributes are true when present: `disabled="false"` still disables an input.

## 3. Forms and validation
```html
<form action="/search" method="get">
  <label for="query">Search products</label>
  <input id="query" name="q" required minlength="2">
  <button type="submit">Search</button>
</form>
```
GET puts form data in the URL query; POST normally sends it in the body. Client-side validation improves UX but server-side validation remains necessary. Disabled controls are generally not submitted; readonly text controls are.

## 4. Script loading
| Script | Download | Execution |
|---|---|---|
| Classic without attributes | Blocks parsing | Immediately after download |
| async | Concurrent with parsing | When ready; order not guaranteed |
| defer | Concurrent with parsing | After parsing, in document order |
| type="module" | Module graph fetched concurrently | Deferred by default |

Deferred classic scripts run before DOMContentLoaded. Async scripts do not necessarily wait for the DOM. The load event waits for relevant dependent resources, unlike DOMContentLoaded.

## 5. Images and performance
```html
<img src="photo.jpg" alt="Mountain landscape" width="640" height="360" loading="lazy">
```
Dimensions reserve space and reduce layout shifts. Lazy-load below-the-fold images, not the main LCP image. Use `srcset` and `sizes` for responsive image selection, and `picture` for art direction or format alternatives.

## Important Points to Remember
- IDs should be unique within a document; classes are reusable.
- `data-*` attributes expose custom data through `dataset`.
- Escape untrusted content; inserting raw HTML can introduce XSS.
- Block and inline layout are CSS behaviors, not immutable properties of HTML tags.

## Common Follow-up Questions
**What is the DOM?** A tree representation of the document exposed through browser APIs.

**Why use a label rather than placeholder?** A label provides a persistent accessible name; placeholders disappear during typing.

**What is the default button type inside a form?** Submit; use type="button" for unrelated actions.
