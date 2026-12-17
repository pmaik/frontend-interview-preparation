# Component Composition

## Overview
Component composition means building complex UI by combining smaller components. React favors composition over inheritance for reusing UI and behavior.

## 1. Children and slots
```jsx
function Card({ title, children, footer }) {
  return <section><h2>{title}</h2>{children}<footer>{footer}</footer></section>;
}
<Card title="Profile" footer={<SaveButton />}><ProfileDetails /></Card>
```
The Card controls layout without knowing the details of its content.

## 2. Compound components
Components such as Tabs, Tabs.List and Tabs.Panel can share state through context while allowing consumers to arrange the UI. This is useful for reusable design systems. Ensure keyboard navigation and accessibility are implemented.

## 3. Composition and performance
```jsx
function Wrapper({ children }) {
  const [open, setOpen] = useState(false);
  return <><button onClick={() => setOpen(!open)}>Toggle</button>
    {open && <p>Details</p>}{children}</>;
}
```
When Wrapper updates its own state, the children element supplied by its parent can retain its identity, allowing React to skip work if nothing else requires rendering.

## Important Points to Remember
- Use custom hooks to share stateful logic, not necessarily UI.
- Lift state to the closest common owner when siblings need coordination.
- Avoid excessive prop drilling, but do not introduce global context for every prop.

## Common Follow-up Questions
**Composition vs inheritance?** Composition combines independent components; inheritance extends a base class. React generally recommends composition.

**Does composition always prevent re-renders?** No. It can improve update boundaries, but state, props and context still matter.
