# Event Bubbling and Capturing

## Overview
DOM events can travel through ancestors in two directions: capturing travels from outer ancestors toward the target, and bubbling travels from the target back toward outer ancestors. The target phase occurs between them.

## 1. Example
```html
<div id="parent"><button id="child">Click</button></div>
```
```js
const parent = document.querySelector('#parent');
const child = document.querySelector('#child');
parent.addEventListener('click', () => console.log('parent capture'), true);
child.addEventListener('click', () => console.log('child'));
parent.addEventListener('click', () => console.log('parent bubble'));
// Click child: parent capture, child, parent bubble
```
## 2. Phases
```text
Window -> Document -> Parent -> Child  (capture toward target)
                              Child  (target)
Window <- Document <- Parent <- Child (bubble if enabled)
```
At the target, capture listeners run before non-capture listeners. Both are in the target phase. event.eventPhase identifies the phase.

## 3. Comparison
| Capturing | Bubbling |
|---|---|
| Ancestors toward target | Target toward ancestors |
| capture: true | Default listener option |
| Early interception | Common delegation pattern |

## 4. React example
```jsx
<div onClickCapture={() => console.log('capture')} onClick={() => console.log('bubble')}>
  <button onClick={() => console.log('button')}>Click</button>
</div>
```
React event propagation generally follows the React component tree, including portals. Native events follow the DOM event path.

## Important Points to Remember
- Not all events bubble; check event.bubbles.
- Capturing and bubbling describe propagation, not asynchronous scheduling.
- Shadow DOM may retarget events and restrict their path depending on composed.

## Common Follow-up Questions
**Which phase runs first?** Capture, then target, then bubble if applicable.

**How enable capture?** Pass `{ capture: true }` to addEventListener.

**Why use bubbling?** To implement delegation and ancestor-level handling.
