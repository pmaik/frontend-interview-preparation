# map filter reduce

## Overview
map transforms each element, filter selects elements that satisfy a condition, and reduce combines elements into one accumulated result. All three accept callbacks and support declarative data processing.

## 1. map
```js
const users = [{id: 1, name: 'Aman'}, {id: 2, name: 'Ravi'}];
const names = users.map(user => user.name);
// ['Aman', 'Ravi']
```
The callback receives value, index and array. map preserves length and holes; it does not modify the original array itself.

## 2. filter
```js
const nums = [1,2,3,4];
nums.filter(n => n % 2 === 0); // [2,4]
```
Truthy callback results keep elements. The returned array is dense and may be shorter.

## 3. reduce
```js
const total = [10,20,30].reduce((acc, n) => acc + n, 0);
// 60
```
The callback receives accumulator, current value, index and array. Its return value becomes the next accumulator.
| Step | Accumulator before | Current | After |
|---|---:|---:|---:|
| 1 | 0 | 10 | 10 |
| 2 | 10 | 20 | 30 |
| 3 | 30 | 30 | 60 |
Without an initial value, reduce uses the first present element and starts at the next present element. An empty array with no initial value throws TypeError.

## 4. Practical examples
```js
const counts = ['a','b','a'].reduce((acc, key) => {
  acc[key] = (acc[key] ?? 0) + 1;
  return acc;
}, Object.create(null));
```
A null-prototype object avoids inherited-key collisions. A Map is another good option.
```js
const total = cart.filter(item => item.selected)
  .reduce((sum, item) => sum + item.price * item.quantity, 0);
```
## 5. Async callbacks
```js
const users = await Promise.all(ids.map(id => fetchUser(id)));
```
map returns promises when its callback is async. filter with an async predicate is incorrect because promises are truthy. forEach does not await callbacks.

## Comparison
| Method | Result | Typical use |
|---|---|---|
| map | Same-length array | Format API data |
| filter | Selected elements | Search results |
| reduce | Any accumulator type | Totals, grouping |
| forEach | undefined | Side effects |

## Important Points to Remember
- All three skip missing array slots and capture initial length.
- Callback mutations can affect subsequent visits.
- Avoid repeatedly spreading a growing accumulator in reduce; it can create quadratic copying work.
- `['1','2','3'].map(parseInt)` produces [1, NaN, NaN] because index is passed as radix. Use `map(x => parseInt(x, 10))`.

## Common Follow-up Questions
**Can reduce implement map and filter?** Yes, by accumulating an array, but native methods are clearer for their specific purpose.

**Does map guarantee purity?** No, callbacks may mutate data or cause side effects.

**Why provide an initial accumulator?** It defines the result type and handles empty inputs safely.
