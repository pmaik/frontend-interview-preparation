# Virtual DOM

## Overview
The Virtual DOM is a common term for React's in-memory description of the UI. When state or props change, React calculates a new description, reconciles it with the previous tree and commits necessary changes to the real DOM. This lets developers describe what the UI should look like instead of manually updating DOM nodes.

## 1. React elements
```jsx
const element = <h1 className="title">Hello</h1>;
```
JSX is transformed into calls that create React elements. An element describes a type, props and optionally a key. It is not a browser DOM node. Treat elements as immutable descriptions.

## 2. Update flow
1. A state update schedules rendering.
2. React calls components to calculate their next output.
3. Reconciliation determines which existing components and host nodes can be reused.
4. During commit, React applies necessary DOM changes.
5. The browser performs style, layout and painting as needed.

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```
React can reuse the button and update its text. It does not need to recreate the whole page.

## 3. Virtual DOM vs real DOM
| Virtual DOM | Real DOM |
|---|---|
| JavaScript UI description | Browser-managed document tree |
| Used to calculate updates | Used by the browser to display content |
| Creating descriptions does not directly trigger layout | DOM changes can invalidate layout or paint |

## Important Points to Remember
- React elements and Fiber nodes are different: Fiber stores work and component identity.
- A component rendering does not imply a DOM mutation.
- Virtual DOM is not inherently faster than every direct DOM implementation. Rendering and reconciliation also have costs.
- React does not compare the entire real DOM with a copied DOM on every update.

## Common Follow-up Questions
**Does React replace the entire DOM on state changes?** No, it reuses compatible nodes and commits necessary changes.

**Does Virtual DOM prevent all reflows?** No. Committed DOM changes can still trigger layout.

**Is Shadow DOM the same thing?** No. Shadow DOM is a browser feature for DOM and style encapsulation.
