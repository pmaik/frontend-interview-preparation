# First Class Functions

## Overview
Functions are first-class values in JavaScript. They can be assigned to variables, stored in data structures, passed as arguments and returned from other functions. This enables callbacks, higher-order functions and functional programming.

## 1. Functions as values
```js
const greet = name => `Hello ${name}`;
const actions = { greet };
const list = [greet];
list[0]('Aman'); // Hello Aman
```
Assigning a function copies its reference, not its implementation.

## 2. Passing and returning functions
```js
function run(fn, value) { return fn(value); }
run(greet, 'Aman');
function createAdder(a) { return b => a + b; }
createAdder(2)(3); // 5
```
The returned function remembers a through a closure.

## 3. Practical use cases
```jsx
function Button({ onSave }) {
  return <button onClick={onSave}>Save</button>;
}
```
React event handlers, array callbacks and middleware all rely on functions being values.

## Important Points to Remember
- Passing fn is different from invoking fn().
- Functions are objects and can have properties.
- Function equality is reference-based: (() => 1) === (() => 1) is false.

## Common Follow-up Questions
**First-class vs higher-order functions?** First-class describes the language's ability to treat functions as values. Higher-order describes a function that accepts or returns functions.

**Are all first-class functions higher-order?** No. A simple add function is a first-class value without being higher-order.
