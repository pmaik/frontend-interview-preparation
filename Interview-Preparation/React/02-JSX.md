# JSX

## Overview
JSX is a syntax extension that lets us describe UI using markup inside JavaScript. A compiler transforms JSX into JavaScript calls that create React elements.

## 1. Expressions and transformation
```jsx
const name = 'Aman';
const element = <h1 className="title">Hello {name}</h1>;
```
Modern JSX transforms typically use functions from `react/jsx-runtime`; older transforms use `React.createElement`. JSX is not HTML or a string.

## 2. Conditional rendering and lists
```jsx
function Users({ users, loading }) {
  if (loading) return <p>Loading...</p>;
  return <ul>{users.map(user => <li key={user.id}>{user.name}</li>)}</ul>;
}
```
Use ternaries for alternatives and fragments (`<>...</>`) to group siblings without an extra DOM node. Components start with uppercase letters; lowercase tags represent host elements.

## 3. Common mistakes
```jsx
{items.length > 0 && <List items={items} />}
```
Using `items.length && ...` can render the number 0. Use an explicit boolean condition. Pass event handlers as functions, not the result of calling them during render.

## Important Points to Remember
- Use `className`, `htmlFor` and camelCase DOM event props.
- React escapes text values by default. `dangerouslySetInnerHTML` requires trusted or sanitized HTML.
- Keys identify siblings; they are not passed as ordinary props.

## Common Follow-up Questions
**Is JSX required?** No, elements can be created using JavaScript APIs.

**Why use fragments?** To group elements without introducing unnecessary DOM nodes.
