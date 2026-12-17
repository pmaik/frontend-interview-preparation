# Map and Set

## Overview
Map stores key-value pairs with keys of any JavaScript type. Set stores unique values. Both were introduced in ES6.

## Syntax and Examples
```js
const map = new Map();
const key = { id: 1 };
map.set(key, 'Aman');
map.get(key); // 'Aman'
map.has(key); // true
map.size; // 1
map.delete(key);
```
```js
const set = new Set([1, 2, 2, 3]);
set.add(4);
set.has(2); // true
console.log([...set]); // [1, 2, 3, 4]
```

## Comparison
| Map | Object |
|---|---|
| Any key type | String or symbol keys |
| size property | No built-in size |
| Direct entry iteration | Object.entries or similar |
| Insertion order | Defined ordering with integer-key rules |

| Set | Array |
|---|---|
| Unique values | Allows duplicates |
| has(value) | includes(value) |
| No indexed access | Indexed access |

## Practical Use Cases
```js
const usersById = new Map(users.map(user => [user.id, user]));
const uniqueTags = [...new Set(tags)];
```
React state:
```js
setSelected(prev => {
  const next = new Set(prev);
  next.add(id);
  return next;
});
```

## Important Points to Remember
- SameValueZero equality: NaN equals NaN and +0 equals -0.
- Objects are compared by identity.
- Both preserve insertion order.
- Average access must be sublinear; O(1) is common but not guaranteed.
- JSON.stringify does not serialize ordinary Map or Set entries by default.
- Create new collection references when updating React state.

## Common Follow-up Questions
**How remove duplicates?** `[...new Set(array)]`.

**Why Map instead of Object?** Arbitrary key types, direct iteration and collection operations.

**Can Map store undefined?** Yes; use has() to distinguish missing keys.

**Does Set deduplicate structurally identical objects?** No, only repeated references.
