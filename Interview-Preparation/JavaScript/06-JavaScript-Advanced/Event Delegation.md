# Event Delegation

## Overview
Event delegation attaches a listener to a common ancestor instead of attaching separate listeners to every child. It uses event propagation, usually bubbling, to handle interactions from descendants. It works well for dynamic lists.

## 1. Example
```html
<ul id="list">
  <li><button data-id="1">Edit</button></li>
  <li><button data-id="2">Edit</button></li>
</ul>
```
```js
const list = document.querySelector('#list');
list.addEventListener('click', event => {
  if (!(event.target instanceof Element)) return;
  const button = event.target.closest('button[data-id]');
  if (!button || !list.contains(button)) return;
  console.log(button.dataset.id);
});
```
closest handles clicks on nested icons or spans inside a button. The containment check ensures the matched element belongs to the intended ancestor.

## 2. Why use it?
- Fewer listener registrations for large collections.
- Newly inserted children work without attaching new listeners.
- Centralized interaction logic.
Delegation is not automatically faster in every case; selector matching and event frequency matter.

## 3. target vs currentTarget
`event.target` is the dispatched target as seen by the listener (possibly retargeted across shadow boundaries). `event.currentTarget` is the element whose listener is currently running.

## 4. Non-bubbling events
focus and blur do not bubble. Use focusin/focusout or capture listeners. mouseenter does not bubble; mouseover does, but relatedTarget checks may be needed to emulate entry behavior.

## 5. React
React generally delegates supported events to its root container (React 17+), with exceptions. JSX onClick handlers are exposed through React's event system; manual delegation is usually unnecessary for ordinary lists. Portal events follow the React tree for React handlers.

## Common Follow-up Questions
**Will stopPropagation affect delegation?** Yes, if propagation stops before the ancestor listener is reached.

**Can delegation work with dynamically added elements?** Yes, provided the event reaches the ancestor and matches the selector.

**Does every event bubble?** No.
