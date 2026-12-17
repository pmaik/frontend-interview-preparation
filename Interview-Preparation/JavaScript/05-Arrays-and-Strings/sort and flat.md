# sort and flat

## Overview
sort reorders array elements in place. flat returns a new array with nested arrays flattened to a specified depth.

## 1. Sorting
```js
[10,2,1].sort(); // [1,10,2]
[10,2,1].sort((a,b) => a-b); // [1,2,10]
const sorted = users.toSorted((a,b) => a.name.localeCompare(b.name));
```
Default sort compares string representations by UTF-16 code units. A comparator returns negative to place a before b, positive for after, and zero for equal ordering. Modern JavaScript requires stable sorting.

## 2. Flattening
```js
const a = [1,[2,[3]]];
a.flat(); // [1,2,[3]]
a.flat(2); // [1,2,3]
a.flat(Infinity); // [1,2,3]
[1,2].flatMap(n => [n,n*2]); // [1,2,2,4]
```
flatMap flattens one level after mapping. flat removes holes at levels it traverses.

## 3. Interview implementation
```js
function flatten(arr, depth = 1) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    if (!(i in arr)) continue;
    const value = arr[i];
    if (Array.isArray(value) && depth > 0) {
      for (const item of flatten(value, depth - 1)) result.push(item);
    } else result.push(value);
  }
  return result;
}
```
This is a simplified implementation for nonnegative integer depth or Infinity. Deep or cyclic inputs need additional handling.

## Important Points to Remember
- sort mutates; use toSorted or [...arr].sort() for immutable updates.
- Comparator should be consistent and free of side effects.
- Sort complexity is implementation-dependent; O(n log n) is common.
- flat only flattens arrays, not arbitrary iterable objects.

## Common Follow-up Questions
**What is stable sorting?** Equal elements retain their original relative order.

**flatMap vs map().flat()?** Both normally produce equivalent one-level results for ordinary arrays, but flatMap avoids an intermediate mapped array.
