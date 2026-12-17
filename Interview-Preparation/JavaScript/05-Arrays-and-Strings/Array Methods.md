# Array Methods

## Overview
JavaScript arrays are dynamic, zero-indexed collections. Array methods help transform, search, combine and modify collections without manually writing loops.

## 1. Common methods
| Method | Purpose | Mutates original? |
|---|---|---|
| push / pop | Add / remove at end | Yes |
| shift / unshift | Remove / add at start | Yes |
| map / filter | Transform / select | No |
| reduce | Accumulate a result | Depends on callback |
| slice / concat | Copy / combine | No |
| splice | Insert, remove, replace | Yes |
| sort / reverse | Reorder | Yes |
| flat / flatMap | Flatten / map then flatten one level | No |
| includes / indexOf | Search | No |
| fill / copyWithin | Replace elements | Yes |
| toSorted / toReversed / toSpliced / with | Copy with changes | No |

## 2. Searching and combining
```js
const nums = [10, 20, 30];
nums.includes(20); // true
nums.indexOf(40); // -1
nums.at(-1); // 30
nums.concat([40]); // [10,20,30,40]
nums.join('-'); // '10-20-30'
```
`includes` uses SameValueZero equality, so it finds NaN; indexOf does not. Objects are compared by reference.

## 3. Creating arrays
```js
Array.from({ length: 3 }, (_, i) => i + 1); // [1,2,3]
Array.of(3); // [3]
new Array(3); // three empty slots
Array.isArray([]); // true
```
Beware of `Array(3).fill({})`: every element refers to the same object. Use Array.from with a factory instead.

## 4. React state updates
```js
setUsers(prev => prev.map(u => u.id === id ? {...u, active: true} : u));
setUsers(prev => prev.filter(u => u.id !== id));
setUsers(prev => [...prev, newUser]);
```
New references allow React to detect updates. Copies are shallow, so copy modified nested objects too.

## Important Points to Remember
- push/pop are typically amortized O(1); shift/unshift typically O(n). These are implementation expectations, not specification guarantees.
- map/filter/reduce usually visit each present element once.
- Sparse arrays behave differently from arrays containing undefined. map skips holes; find visits them as undefined.
- Non-mutating methods can still cause mutation through callbacks.

## Common Follow-up Questions
**Why use Array.isArray instead of instanceof?** It works across realms such as iframes.

**Does slice deep-copy an array?** No, nested references are shared.

**How remove duplicates?** `[...new Set(items)]` for identity-based uniqueness.
