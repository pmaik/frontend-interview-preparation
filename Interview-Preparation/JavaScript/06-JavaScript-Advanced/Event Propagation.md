# Event Propagation

## Overview
Event propagation is the process by which a DOM event travels along its event path through capture, target and, when enabled, bubble phases. JavaScript provides methods to control propagation and default browser behavior independently.

## 1. Controlling events
| Method | Effect |
|---|---|
| stopPropagation() | Stops further propagation to other nodes |
| stopImmediatePropagation() | Also stops remaining listeners on the current node |
| preventDefault() | Cancels default action if cancelable and not passive |

```js
button.addEventListener('click', e => {
  e.stopPropagation();
  console.log('first');
});
button.addEventListener('click', () => console.log('second'));
// Both run; ancestor bubble listeners do not run.
```
Replace stopPropagation with stopImmediatePropagation and the second listener will not run.

## 2. Default behavior
```js
form.addEventListener('submit', e => {
  e.preventDefault();
  submitViaApi();
});
```
preventDefault does not stop propagation. Returning false from a native addEventListener callback does not cancel the event.

## 3. Listener options
```js
const controller = new AbortController();
window.addEventListener('scroll', handler, {
  passive: true, signal: controller.signal
});
controller.abort(); // removes listener
```
`once: true` removes a listener after invocation. Passive listeners promise not to cancel the default action.

## 4. Custom events
```js
child.dispatchEvent(new CustomEvent('item:selected', {
  detail: { id: 1 }, bubbles: true, composed: true
}));
```
dispatchEvent invokes listeners synchronously. Custom events do not bubble by default. composed controls crossing shadow boundaries; composedPath() exposes the visible event path.

## Important Points to Remember
- stopPropagation does not undo listeners that already ran.
- target and currentTarget can differ.
- Avoid stopping propagation unnecessarily; it may break analytics or delegation.

## Common Follow-up Questions
**Does preventDefault stop bubbling?** No.

**Can passive listeners call preventDefault effectively?** No.

**How stop other listeners on the same element?** Use stopImmediatePropagation.
