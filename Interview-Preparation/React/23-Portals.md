# Portals

## Overview
A portal renders React children into a different DOM container while keeping them in the same React component tree. It is commonly used for modals, tooltips and overlays.

## Example
```jsx
import { createPortal } from 'react-dom';
function Modal({ children }) {
  return createPortal(<div role="dialog" aria-modal="true">{children}</div>, document.body);
}
```
The DOM node is placed under body, but context and React event propagation follow the logical React tree.

## Practical considerations
Portals can escape an ancestor's overflow clipping or stacking context, but CSS stacking rules still apply at the destination. For accessible modals, implement focus management, Escape handling, an accessible name, background interaction restrictions and focus restoration. A portal alone does not provide these features.

## Important Points to Remember
- The destination DOM node must exist.
- Changing the destination can recreate portal content.
- React events bubble through the React tree even if DOM ancestry differs.
- In SSR applications, avoid accessing document during server rendering.

## Common Follow-up Questions
**Does context work inside a portal?** Yes.

**Is a portal a separate React root?** No, it remains part of the originating React tree.

**Why use a portal for a modal?** It helps avoid layout constraints from ancestor DOM elements.
