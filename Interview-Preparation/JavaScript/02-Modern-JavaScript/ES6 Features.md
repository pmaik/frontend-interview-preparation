# ES6 Features

## Overview
ES6 (ECMAScript 2015) was a major JavaScript update that introduced features to make code more readable, reusable and maintainable.

## Major Features
| Feature | Purpose |
|---|---|
| let and const | Block-scoped variables |
| Arrow functions | Concise functions with lexical this |
| Destructuring | Extract values from objects and arrays |
| Spread and rest | Expand and collect values |
| Template literals | String interpolation |
| Default parameters | Default values for undefined arguments |
| Classes | Prototype-based inheritance |
| Modules | Import and export code |
| Promises | Handle asynchronous results |
| Map and Set | Collections |
| Symbols | Unique primitive values |
| Generators | Pause and resume execution |

## Syntax and Examples
```js
const greet = (name = 'Guest') => `Hello ${name}`;
const [first, ...remaining] = [1, 2, 3];
const { name } = { name: 'Aman' };
```
Modules:
```js
// math.js
export const add = (a, b) => a + b;
// app.js
import { add } from './math.js';
```

## Practical Use Cases
React applications use modules, arrow functions, destructuring and immutable state updates extensively. Promises help manage API requests.

## Important Points to Remember
- Object spread arrived in ES2018; array spread arrived in ES6.
- Async/await arrived in ES2017; optional chaining and nullish coalescing in ES2020.
- const prevents reassignment, not object mutation.
- Arrow functions cannot be constructors.

## Common Follow-up Questions
**Why prefer let and const over var?** They provide block scope and prevent accidental redeclarations.

**Are classes based on prototypes?** Yes, with additional class-specific semantics.

**Transpiling vs polyfilling?** Transpiling transforms syntax; polyfilling provides missing runtime functionality.
