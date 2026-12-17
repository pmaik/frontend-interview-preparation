# IIFE

## Overview
An Immediately Invoked Function Expression (IIFE) is a function expression that executes immediately after creation. It is useful for isolated scope and one-time initialization.

## 1. Syntax
```js
(function() {
  const secret = 42;
  console.log(secret);
})();
(() => console.log('Initialized'))();
```
Parentheses make the function an expression; the final parentheses invoke it.

## 2. Returning values and private state
```js
const counter = (() => {
  let count = 0;
  return { increment: () => ++count };
})();
counter.increment(); // 1
counter.increment(); // 2
```
The returned function retains count through closure without exposing the binding directly.

## 3. Async IIFE
```js
(async () => {
  try {
    const res = await fetch('/api/users');
    if (!res.ok) throw new Error('Request failed');
    console.log(await res.json());
  } catch (error) { console.error(error); }
})();
```
Useful when await is needed in a context that does not support top-level await.

## Important Points to Remember
- Modules and block scope reduce the need for traditional IIFEs.
- A leading semicolon can prevent accidental parsing as a continuation of the preceding expression.
- An IIFE does not prevent returned objects from being modified.

## Common Follow-up Questions
**Does an IIFE execute only once?** Once per evaluation of that expression.

**Can an IIFE accept arguments?** Yes, `(function(x) { return x * 2; })(3)`.
