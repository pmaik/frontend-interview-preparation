# Spread and Rest Operators

## Overview
Spread and rest use the same three-dot syntax (`...`) but have opposite purposes. Spread expands values, while rest collects remaining values.

## Syntax and Examples
```js
const nums = [1, 2, 3];
const copy = [...nums];
Math.max(...nums); // 3
const user = { name: 'Aman', age: 25 };
const updated = { ...user, age: 26 };
```
Rest:
```js
function sum(...numbers) {
  return numbers.reduce((total, n) => total + n, 0);
}
sum(1, 2, 3); // 6
const [first, ...remaining] = nums;
const { name, ...details } = user;
```

## Comparison
| Spread | Rest |
|---|---|
| Expands values | Collects remaining values |
| Calls and literals | Parameters and destructuring |
| Multiple spreads allowed in literals | Must be last in its pattern |

## Practical Use Cases
Immutable React state updates:
```js
setUsers(prev => [...prev, newUser]);
setUser(prev => ({
  ...prev,
  address: { ...prev.address, city: 'Delhi' }
}));
```

## Important Points to Remember
- Spread creates shallow copies.
- Array and argument spread require iterables.
- Object spread copies own enumerable properties, including symbols, not prototypes or descriptors.
- Later properties override earlier ones.
- Rest parameters are real arrays.
- Very large argument spreads may exceed engine limits.

## Common Follow-up Questions
**Does spread deep-copy nested objects?** No, nested references remain shared.

**Can a plain object be spread into an array?** Only if it implements the iterable protocol.

**Rest vs arguments?** Rest is a real array of remaining arguments; arguments is array-like and belongs to non-arrow functions.
