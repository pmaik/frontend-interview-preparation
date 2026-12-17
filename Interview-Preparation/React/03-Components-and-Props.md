# Components and Props

## Overview
A component is a reusable function or class that describes UI. Props are read-only inputs passed to a component. Function components are the usual choice in modern React.

## 1. Passing props and callbacks
```jsx
function UserCard({ user, onSelect }) {
  return <button onClick={() => onSelect(user.id)}>{user.name}</button>;
}
function App() {
  return <UserCard user={{ id: 1, name: 'Aman' }} onSelect={console.log} />;
}
```
Children do not directly modify parent state. They call a callback provided by the parent.

## 2. Composition and children
```jsx
function Card({ children, title }) {
  return <section><h2>{title}</h2>{children}</section>;
}
<Card title="Profile"><Profile /></Card>
```
Composition allows flexible layouts without inheritance or excessive configuration props.

## 3. Props vs state
| Props | State |
|---|---|
| Inputs from parent | Component-owned memory |
| Read-only | Updated through React APIs |
| Changes may trigger rendering | Updates schedule rendering |

## Important Points to Remember
- Do not mutate objects received as props.
- Default parameters apply when a prop is undefined, not null.
- A parent render normally renders its children unless React can skip them.
- Define component types outside other components to avoid accidental remounts.

## Common Follow-up Questions
**What is prop drilling?** Passing props through intermediate components that do not need them. Composition or context may help.

**Should props be copied into state?** Usually no; derive values from props unless intentionally maintaining independent editable state.
