# Optional Chaining

## Overview
Optional chaining (`?.`) safely accesses properties or calls methods when a value might be null or undefined. It returns undefined instead of throwing for that nullish value.

## Syntax and Examples
```js
const user = { profile: null };
user.profile?.name; // undefined
user.address?.city; // undefined
const first = users?.[0];
onSuccess?.();
```
Short-circuiting:
```js
let i = 0;
const data = null;
data?.[i++];
console.log(i); // 0
```

## Practical Use Cases
```jsx
const name = response?.data?.user?.name ?? 'Guest';
return <p>{name}</p>;
```
Useful for optional API fields and callbacks.

## Comparison
| Optional chaining | Logical AND |
|---|---|
| Stops for null or undefined | Stops for any falsy value |
| Returns undefined when stopped | Returns the falsy operand |

## Important Points to Remember
- Does not stop for 0, false or empty strings.
- `obj?.a.b` can throw if obj exists but a is nullish.
- `(obj?.a).b` breaks the continuous chain.
- Undeclared root variables still throw ReferenceError.
- Optional calls still throw if the value exists but is not callable.
- Cannot be used as an assignment target.

## Common Follow-up Questions
**Can we use it with arrays and functions?** Yes, `arr?.[0]` and `fn?.()`.

**Should we use it everywhere?** No. Validate required data rather than silently hiding bugs.

**Difference from ?? ?** Optional chaining safely accesses values; ?? provides a fallback.
