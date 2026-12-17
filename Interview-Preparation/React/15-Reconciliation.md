# Reconciliation

## Overview
Reconciliation is the process React uses to determine how the new element tree relates to the existing tree. React uses element types, keys and positions to decide whether to preserve component identity, update existing nodes or replace a subtree.

## 1. Different element types
```jsx
return isEditing ? <Editor /> : <Preview />;
```
Switching between different component types at the same position unmounts the previous subtree and mounts the new one. Its local state is reset.

## 2. Same element type
```jsx
return <input className={active ? 'active' : 'normal'} />;
```
React can preserve the DOM input and update its class. For the same component type at the same identity, React preserves its state while rendering with new props.

## 3. Keys and lists
```jsx
items.map(item => <Row key={item.id} item={item} />);
```
Keys identify siblings across insertions, deletions and reorderings. Stable IDs allow React to associate the correct state with each item. Keys are local to a sibling collection, not globally unique.

Without explicit keys, React generally matches children by position. Inserting at the start of a list can therefore associate existing component state with the wrong data.

## 4. State preservation and reset
```jsx
function ChatScreen({ contact }) {
  return <Chat key={contact.id} contact={contact} />;
}
```
Changing the key intentionally resets the Chat component, including its input state and effects. This is useful when switching between different conversations.

## 5. Avoid nested component definitions
```jsx
function Parent() {
  function Child() { return <input />; }
  return <Child />;
}
```
Each Parent render creates a new Child function identity. React can treat it as a different component type and reset its state. Define Child at module scope instead.

## 6. Why reconciliation is efficient
A general minimum-edit tree comparison can be expensive. React uses practical heuristics based on types and keys rather than finding a globally optimal tree edit sequence. Matching sibling lists is typically linear in their size; total rendering cost depends on the work performed by components and the tree structure.

## Important Points to Remember
- Same type and identity generally preserve state; changed type or key resets it.
- A key is not passed as a normal prop. Pass id separately if needed.
- Reconciliation is part of rendering, while DOM mutations happen in commit.
- React may render a component even when its DOM output remains unchanged.

## Common Follow-up Questions
**Why are random keys bad?** They cause remounts and loss of state on subsequent renders.

**Can two components with identical JSX have independent state?** Yes, state belongs to their positions and identities in the tree.

**Does React always perform the minimum possible DOM operations?** No, its reconciliation strategy is heuristic.

**How can you reset a form without manually clearing each field?** Change the form component's key when its logical identity changes.
