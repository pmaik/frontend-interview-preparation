# Higher Order Functions

## Overview
A higher-order function takes another function as an argument, returns a function, or both. JavaScript supports this because functions are first-class values. Higher-order functions help reuse behavior and separate workflow from implementation.

## 1. Functions as arguments
```js
function calculate(a, b, operation) { return operation(a, b); }
calculate(2, 3, (a, b) => a + b); // 5
calculate(2, 3, (a, b) => a * b); // 6
```
calculate controls the workflow while the callback supplies the operation.

## 2. Functions returning functions
```js
const multiplyBy = factor => number => number * factor;
const double = multiplyBy(2);
double(5); // 10
```
The returned function retains factor through a closure.

## 3. Built-in methods
| Method | Purpose | Return |
|---|---|---|
| map | Transform elements | Array |
| filter | Select matches | Array |
| reduce | Accumulate | Accumulator |
| find | First match | Element or undefined |
| some | At least one match | Boolean |
| every | All match | Boolean |
| forEach | Execute callback | undefined |

```js
const nums = [1, 2, 3, 4];
nums.filter(n => n % 2 === 0).map(n => n * 10); // [20, 40]
nums.reduce((sum, n) => sum + n, 0); // 10
```

## 4. Simplified map implementation
```js
function customMap(array, callback) {
  const length = array.length;
  const result = new Array(length);
  for (let i = 0; i < length; i++) {
    if (i in array) result[i] = callback(array[i], i, array);
  }
  return result;
}
```
This preserves sparse array holes but is not a complete native polyfill (it omits thisArg, generic receivers and species semantics).

## 5. Logging and debounce wrappers
```js
function withLogging(fn) {
  return function(...args) {
    console.log(fn.name);
    return fn.apply(this, args);
  };
}
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}
```
The ordinary wrapper preserves call-time this. Debounce remembers timer through closure. Production versions may need cancellation and flush support.

## 6. React higher-order components
```jsx
function withLoading(Component) {
  return function Wrapped({ loading, ...props }) {
    return loading ? <p>Loading...</p> : <Component {...props} />;
  };
}
const EnhancedList = withLoading(UserList);
```
A HOC accepts a component and returns an enhanced component. Create it outside render to avoid remounting due to changing component identity. Custom hooks are often simpler for sharing stateful logic.

## 7. Async callbacks
```js
const results = await Promise.all(ids.map(id => fetchUser(id)));
```
map returns an array of promises when its callback is async. forEach does not wait for async callbacks; use for...of for sequential execution.

## Important Points to Remember
- HOFs need not be pure or asynchronous.
- Closures and higher-order functions are related but distinct concepts.
- Chaining array methods can allocate intermediate arrays; optimize only when necessary.

## Common Follow-up Questions
**Is every callback a HOF?** No; only if it independently accepts or returns functions.

**Why use reduce?** To accumulate a result, rather than perform a one-to-one transformation.

**How do HOFs help frontend development?** Reusable wrappers, middleware, event handlers and data transformations.
