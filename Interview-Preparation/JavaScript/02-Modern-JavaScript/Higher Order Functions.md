# Higher Order Functions

## Overview
A higher-order function is a function that takes another function as an argument, returns a function, or does both. JavaScript supports higher-order functions because functions are first-class values: they can be stored in variables, passed as arguments and returned from other functions.

Higher-order functions help us reuse behavior, separate concerns and write declarative code.

## 1. Functions as arguments
```js
function calculate(a, b, operation) {
  return operation(a, b);
}
const add = (a, b) => a + b;
const multiply = (a, b) => a * b;

calculate(2, 3, add); // 5
calculate(2, 3, multiply); // 6
```
calculate controls the workflow while the callback defines the operation.

## 2. Functions returning functions
```js
function createMultiplier(factor) {
  return function(number) {
    return number * factor;
  };
}
const double = createMultiplier(2);
const triple = createMultiplier(3);
double(5); // 10
triple(5); // 15
```
The returned function retains access to factor through a closure.

## 3. Built-in higher-order functions
```js
const numbers = [1, 2, 3, 4];
numbers.map(n => n * 2); // [2, 4, 6, 8]
numbers.filter(n => n % 2 === 0); // [2, 4]
numbers.reduce((sum, n) => sum + n, 0); // 10
numbers.find(n => n > 2); // 3
numbers.some(n => n > 3); // true
numbers.every(n => n > 0); // true
```

| Method | Purpose | Return |
|---|---|---|
| map | Transform elements | Array |
| filter | Select matching elements | Array |
| reduce | Accumulate values | Accumulator |
| find | Find first matching element | Element or undefined |
| some | Check at least one match | Boolean |
| every | Check all elements | Boolean |
| forEach | Execute callback for elements | undefined |

## 4. Implementing a simplified map
```js
function customMap(array, callback) {
  const result = new Array(array.length);
  const length = array.length;
  for (let i = 0; i < length; i++) {
    if (i in array) {
      result[i] = callback(array[i], i, array);
    }
  }
  return result;
}
customMap([1, 2, 3], n => n * 2); // [2, 4, 6]
```
This demonstrates callback invocation and sparse array handling. It is not a full specification-compliant Array.prototype.map polyfill: it omits generic receivers, species behavior, thisArg and other details.

## 5. Practical example: logging wrapper
```js
function withLogging(fn) {
  return function(...args) {
    console.log('Calling', fn.name);
    return fn.apply(this, args);
  };
}
const loggedAdd = withLogging(function add(a, b) {
  return a + b;
});
loggedAdd(2, 3); // 5
```
Using a normal function and apply preserves the call-time this and forwards arguments.

## 6. Practical example: debounce
```js
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
const search = debounce(query => {
  console.log('Search:', query);
}, 300);
search('r');
search('react'); // Only latest call runs after delay
```
The wrapper retains timer state through a closure. Production implementations may need cancel, flush and leading-edge options.

## 7. Higher-order components in React
A higher-order component (HOC) is a function that accepts a component and returns an enhanced component.
```jsx
function withLoading(Component) {
  return function WithLoading({ loading, ...props }) {
    if (loading) return <p>Loading...</p>;
    return <Component {...props} />;
  };
}
const UserListWithLoading = withLoading(UserList);
```
HOCs are useful for cross-cutting behavior. Custom hooks often provide a simpler way to reuse stateful logic in modern React. Avoid creating HOCs inside render because that creates new component identities.

## 8. Comparison
| Concept | Meaning |
|---|---|
| First-class function | Function can be treated as a value |
| Higher-order function | Accepts or returns functions |
| Callback | Function supplied to another function for invocation |
| Closure | Function retains access to its lexical environment |
| HOC | Function that transforms a React component |

## Important Points to Remember
- Higher-order functions can be synchronous or asynchronous.
- They are not necessarily pure.
- A callback is not automatically asynchronous.
- `map(async fn)` returns an array of promises; use Promise.all when appropriate.
- `forEach(async fn)` does not wait for callbacks to finish.
- Chaining map and filter creates intermediate arrays; consider alternatives for very large data sets when profiling shows a need.
- Avoid unnecessary abstractions that make code harder to understand.

## Common Follow-up Questions
**Is every callback a higher-order function?** No. A callback is a function passed to another function; it is higher-order only if it independently accepts or returns functions.

**Why are map and filter higher-order functions?** They accept callback functions.

**Can a higher-order function return another higher-order function?** Yes.

**What is the relation between closures and higher-order functions?** Returned functions often use closures to remember configuration, but a higher-order function does not have to capture state.

**Why use reduce instead of map?** Reduce is useful for accumulating a result, while map is clearer for one-to-one transformations.

**How do higher-order functions help in frontend development?** They enable reusable event wrappers, data transformations, middleware, debounce and component enhancements.
