# React Basics

## Overview
React is a declarative JavaScript library for building user interfaces from reusable components. We describe what the UI should look like for the current props and state, and React updates the host environment to match.

## 1. Declarative vs imperative
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```
Instead of manually selecting and updating DOM nodes, we update state. React calculates the next UI and commits necessary changes.

## 2. Core concepts
- Components: reusable units of UI.
- Props: inputs supplied by parents.
- State: component memory that can trigger rendering.
- One-way data flow: parents pass data down; children can call callbacks to request changes.
- Reconciliation: React matches previous and next trees to preserve or replace component identity.

## 3. Rendering vs committing
Rendering means calling components to calculate UI. Committing means applying necessary DOM changes and running commit-related work. A render does not necessarily change the DOM. Browser painting is a separate step.

## Important Points to Remember
React is not a complete application framework. Routing, server data and build tooling can be provided by other libraries or frameworks. React is not automatically faster than direct DOM operations; architecture and workload matter.

## Common Follow-up Questions
**Why should rendering be pure?** React may call rendering logic more than once or abandon a render. Side effects during rendering can produce incorrect behavior.

**What is a React element?** A description of UI, not an actual DOM node.
