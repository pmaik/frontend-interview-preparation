# Browser Events

## Overview
Browser events notify JavaScript about interactions or changes, such as clicks, input, keyboard actions and document loading. Event listeners receive an Event object and can respond to it.

## Registration and cleanup
```js
const controller = new AbortController();
button.addEventListener('click', event => {
  console.log(event.target, event.currentTarget);
}, { signal: controller.signal });
// Cleanup
controller.abort();
```
Options include capture, once, passive and signal. removeEventListener requires the same callback reference and capture flag.

## Event phases
Capture travels from ancestors toward the target, then target listeners run, then bubbling travels outward for bubbling events.
```js
parent.addEventListener('click', () => console.log('capture'), true);
child.addEventListener('click', () => console.log('target'));
parent.addEventListener('click', () => console.log('bubble'));
```
Clicking child logs capture, target, bubble.

## Delegation
```js
list.addEventListener('click', e => {
  const button = e.target instanceof Element && e.target.closest('button[data-id]');
  if (button && list.contains(button)) select(button.dataset.id);
});
```
## Default actions and propagation
preventDefault cancels a cancelable default action; stopPropagation stops travel to other nodes; stopImmediatePropagation also stops later listeners on the current node. Passive listeners cannot cancel defaults.

## Document lifecycle
DOMContentLoaded fires after parsing and deferred/module scripts have executed; load waits for dependent resources such as images (excluding lazy-loaded resources).

## React use case
React event handlers receive SyntheticEvent wrappers. Use onClickCapture for capture handlers and clean up native subscriptions in effects.

## Follow-up Questions
**target vs currentTarget?** Origin (possibly retargeted by shadow DOM) vs node whose listener is executing.

**Do all events bubble?** No; focus and blur do not, but focusin and focusout do.

**Are dispatchEvent listeners asynchronous?** No, dispatchEvent invokes listeners synchronously.
