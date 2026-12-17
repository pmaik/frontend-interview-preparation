# Iterators and Generators

## Overview
An iterator provides values one at a time through next(). A generator is a special function that can pause using yield and resume later. Generators simplify creating iterators.

## How Does It Work?
An iterable implements Symbol.iterator, which returns an iterator. next() returns an object containing value and done.
```js
const iterator = [10, 20][Symbol.iterator]();
iterator.next(); // { value: 10, done: false }
iterator.next(); // { value: 20, done: false }
iterator.next(); // { value: undefined, done: true }
```

### Generators
```js
function* numbers() {
  yield 1;
  yield 2;
  return 3;
}
const gen = numbers();
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: true }
```
Calling the generator does not immediately execute its body. Each next() resumes it.

### Lazy sequence
```js
function* ids() {
  let id = 1;
  while (true) yield id++;
}
const nextId = ids();
nextId.next().value; // 1
```

## Practical Use Cases
Lazy data processing, custom collections and async generators for paginated or streaming data.

## Comparison
| Iterator | Generator |
|---|---|
| Implements next() | Created using function* |
| State may be manual | Execution state retained automatically |
| Not necessarily iterable | Iterable iterator |

## Important Points to Remember
- for...of consumes iterable values; for...in enumerates string property keys.
- Plain objects are not iterable by default.
- Generator return values are not included in for...of.
- yield* delegates to another iterable.
- Generators are not automatically asynchronous.
- Never spread an infinite generator into an array.

## Common Follow-up Questions
**yield vs return?** yield pauses; return completes execution.

**Can we pass values into a generator?** next(value) supplies the result of a suspended yield expression; the first argument is ignored.

**Are all iterators iterable?** No.
