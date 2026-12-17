# Array Polyfills

## Overview
A polyfill implements functionality that a runtime does not provide. In interviews, implementing array methods tests callback behavior, iteration, sparse arrays, accumulator logic and edge cases.

## 1. map
```js
function myMap(arr, fn, thisArg) {
  if (typeof fn !== 'function') throw new TypeError('Expected function');
  const len = arr.length;
  const result = new Array(len);
  for (let i = 0; i < len; i++) {
    if (i in arr) result[i] = fn.call(thisArg, arr[i], i, arr);
  }
  return result;
}
```
Preserve indices and holes instead of pushing every value.

## 2. filter
```js
function myFilter(arr, fn, thisArg) {
  if (typeof fn !== 'function') throw new TypeError('Expected function');
  const len = arr.length;
  const result = [];
  for (let i = 0; i < len; i++) {
    if (!(i in arr)) continue;
    const value = arr[i];
    if (fn.call(thisArg, value, i, arr)) result.push(value);
  }
  return result;
}
```
Read the value before calling the predicate, since the predicate might mutate the array.

## 3. reduce
```js
function myReduce(arr, fn, ...initial) {
  if (typeof fn !== 'function') throw new TypeError('Expected function');
  const len = arr.length;
  let i = 0, acc;
  if (initial.length) acc = initial[0];
  else {
    while (i < len && !(i in arr)) i++;
    if (i === len) throw new TypeError('Empty reduce');
    acc = arr[i++];
  }
  for (; i < len; i++) {
    if (i in arr) acc = fn(acc, arr[i], i, arr);
  }
  return acc;
}
```
Explicit undefined is a valid initial value. Check argument presence rather than its truthiness.

## 4. find, some and every
```js
function myFind(arr, fn, thisArg) {
  if (typeof fn !== 'function') throw new TypeError('Expected function');
  const len = arr.length;
  for (let i = 0; i < len; i++) {
    const value = arr[i];
    if (fn.call(thisArg, value, i, arr)) return value;
  }
}
function mySome(arr, fn, thisArg) {
  if (typeof fn !== 'function') throw new TypeError('Expected function');
  const len = arr.length;
  for (let i = 0; i < len; i++) {
    if (i in arr && fn.call(thisArg, arr[i], i, arr)) return true;
  }
  return false;
}
function myEvery(arr, fn, thisArg) {
  if (typeof fn !== 'function') throw new TypeError('Expected function');
  const len = arr.length;
  for (let i = 0; i < len; i++) {
    if (i in arr && !fn.call(thisArg, arr[i], i, arr)) return false;
  }
  return true;
}
```
find visits holes; some/every skip them. All short-circuit.

## 5. Test cases
```js
myMap([1,2], x => x*2); // [2,4]
myMap([,2], x => x*2); // [empty,4]
myFilter([0,1,2], Boolean); // [1,2]
myReduce([], (a,b) => a+b, 0); // 0
mySome([], Boolean); // false
myEvery([], Boolean); // true
```

## Important Points to Remember
- These are interview-level implementations for ordinary arrays, not complete ECMAScript polyfills. Generic receivers, length conversion, species and other specification details are omitted.
- Capture length before iteration; do not iterate newly appended elements beyond it.
- Use `i in arr` where the native method checks property presence.
- Avoid modifying Array.prototype in production unless using a vetted compatibility polyfill.

## Common Follow-up Questions
**Why not use for...of for map?** It visits holes as undefined and does not capture initial length in the same way.

**Why use call?** To support the optional thisArg for ordinary callbacks.

**What is the complexity?** Typically O(n) time; map/filter allocate up to O(n) output space, while search methods can stop early.
