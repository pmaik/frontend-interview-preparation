# slice vs splice

## Overview
slice returns a shallow copy of a portion of an array without modifying it. splice modifies an array by removing, inserting or replacing elements and returns the removed elements.

```js
const a = [1,2,3,4];
a.slice(1,3); // [2,3], a unchanged
a.slice(-2); // [3,4]
a.splice(1,2,9); // [2,3], a becomes [1,9,4]
```
| Feature | slice(start,end) | splice(start,deleteCount,...items) |
|---|---|---|
| Mutates | No | Yes |
| Second argument | Exclusive end index | Number to delete |
| Return | Copied elements | Removed elements |
| Negative start | Counts from end | Counts from end |

## Practical examples
```js
const page = items.slice(pageIndex * size, (pageIndex + 1) * size);
const updated = items.toSpliced(2, 1, replacement); // modern JS
```
For React state, use toSpliced or copy before calling splice.

## Important Points to Remember
- slice() copies the whole array shallowly.
- splice(start) removes all elements from start onward; splice(start, undefined) removes zero.
- slice does not insert elements.
- String.slice exists, but strings have no splice method.

## Common Follow-up Questions
**How insert without deleting?** `arr.splice(index, 0, value)`.

**Does slice copy nested objects?** No, their references remain shared.
