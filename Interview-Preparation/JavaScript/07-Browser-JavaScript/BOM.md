# BOM

## Overview
The Browser Object Model (BOM) is an informal name for browser APIs that interact with the window and browser environment rather than only document content.

## Common APIs
| API | Purpose |
|---|---|
| window | Browser global object and window APIs |
| location | Current URL and navigation |
| history | Session history navigation |
| navigator | Browser capabilities |
| screen | Display information |

```js
const params = new URLSearchParams(location.search);
const page = params.get('page');
history.pushState({ page: 2 }, '', '?page=2');
window.addEventListener('popstate', event => {
  console.log(event.state);
});
```
## Important Points
- pushState changes the URL without loading a new document; it does not itself fire popstate.
- replaceState replaces the current entry.
- location.assign navigates; location.replace replaces the current history entry.
- Browser APIs may be unavailable during server rendering.

## Follow-up Questions
**BOM vs DOM?** BOM concerns the browser environment; DOM represents the document.

**Why check window in Next.js?** Server-side execution has no browser window.
