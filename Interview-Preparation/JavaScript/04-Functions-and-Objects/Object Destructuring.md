# Object Destructuring

## Overview
Object destructuring extracts properties into variables using their names. It makes code more readable and supports aliases, defaults, nested patterns and rest properties.

## 1. Syntax
```js
const user = { name: 'Aman', age: 25, address: { city: 'Delhi' } };
const { name: fullName, age, role = 'user' } = user;
const { address: { city } } = user;
const { name, ...rest } = user;
```
Aliases change the local variable name, not the original property. Rest collects remaining own enumerable properties.

## 2. Defaults and safe access
```js
const { x = 10 } = { x: null }; // x is null
const { y = 10 } = {}; // y is 10
const { city: safeCity } = user.address ?? {};
```
Defaults apply only to undefined. Nested patterns can throw when intermediate values are nullish.

## 3. React and function parameters
```jsx
function Profile({ name, avatar = '/default.png' }) {
  return <img src={avatar} alt={name} />;
}
```
```js
function request({ page = 1, limit = 20 } = {}) {
  return { page, limit };
}
request(); // { page: 1, limit: 20 }
```
The parameter default handles undefined, not null.

## Important Points to Remember
- Destructuring does not deep-clone nested objects.
- Named extraction can read inherited properties; rest only collects own enumerable properties.
- Computed keys are supported: `const { [key]: value } = obj`.
- Assignment to existing variables requires parentheses: `({ name } = user)`.

## Common Follow-up Questions
**Can we rename and default together?** Yes, `const { name: label = 'Guest' } = user`.

**Object vs array destructuring?** Object patterns use property names; array patterns use iteration order.
