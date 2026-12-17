# LocalStorage and SessionStorage

## Overview
Web Storage stores string key-value pairs in the browser. localStorage normally persists across sessions; sessionStorage is scoped to an origin and a top-level browsing context and normally survives reloads but ends when that tab session ends.

| Feature | localStorage | sessionStorage |
|---|---|---|
| Lifetime | Until cleared or evicted | Tab session |
| Scope | Origin (subject to partitioning) | Origin and tab |
| API | Synchronous | Synchronous |
| Sent with requests | No | No |

```js
localStorage.setItem('preferences', JSON.stringify({ theme: 'dark' }));
try {
  const prefs = JSON.parse(localStorage.getItem('preferences') ?? '{}');
  console.log(prefs.theme);
} catch (error) {
  console.error('Storage unavailable or invalid', error);
}
sessionStorage.setItem('step', '2');
```
## Cross-tab synchronization
```js
window.addEventListener('storage', e => {
  if (e.key === 'preferences') refreshPreferences();
});
```
The storage event is delivered to other eligible documents, not the document making the change.

## Practical use cases
Store theme preferences or non-sensitive drafts. Use IndexedDB for larger structured asynchronous storage. Storage quotas vary and writes can throw.

## Security
Both stores are accessible to scripts in their origin; XSS can expose stored tokens. Prefer appropriately configured HttpOnly cookies for session credentials when architecture permits. Do not treat browser storage as trusted input.

## Follow-up Questions
**Can we store objects directly?** Serialize them first; storage values are strings.

**Does sessionStorage survive refresh?** Yes, normally.

**Why avoid large storage reads during render?** Synchronous operations can block the main thread.
