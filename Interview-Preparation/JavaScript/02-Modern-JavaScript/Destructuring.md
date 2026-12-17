# Destructuring

## Overview
Destructuring allows us to extract values from arrays or properties from objects into variables. It reduces repetitive property access.

## Syntax and Examples
```js
const user = { name: 'Aman', age: 25 };
const { name, age } = user;
const { name: userName, city = 'Delhi' } = user;
const [first, , third] = [10, 20, 30];
const [head, ...tail] = [1, 2, 3];
```
Object destructuring uses property names; array destructuring uses iteration order.

### Nested destructuring
```js
const user = { address: { city: 'Delhi' } };
const { address: { city } } = user;
```

### Function parameters
```js
function greet({ name = 'Guest' } = {}) {
  return `Hello ${name}`;
}
```

## Practical Use Cases
```jsx
function Profile({ name, email }) {
  return <p>{name}: {email}</p>;
}
const [count, setCount] = useState(0);
```

## Important Points to Remember
- Defaults apply only to undefined, not null.
- Destructuring does not deep-clone objects.
- Object destructuring from null or undefined throws TypeError.
- Rest must appear last.
- Assignment to existing variables: `({ name } = user)`.

## Common Follow-up Questions
**Can we rename properties?** Yes, `const { name: fullName } = user`.

**Can we swap variables?** Yes, `[a, b] = [b, a]`.

**What if a property is missing?** It becomes undefined unless a default is provided.
