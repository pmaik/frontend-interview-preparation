# Function Declaration vs Expression

## Overview
A function declaration defines a function as a statement, while a function expression creates a function value as part of an expression. Both can implement the same logic, but differ in initialization, naming and where they can appear.

## 1. Declaration and hoisting
```js
console.log(add(2, 3)); // 5
function add(a, b) { return a + b; }
```
During scope initialization, the declaration's binding is initialized with the function object. This is why it can be called before its declaration in the same scope.

## 2. Function expressions
```js
const add = function(a, b) { return a + b; };
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);
};
```
The expression is evaluated at runtime. A named expression provides a local name useful for recursion and debugging.

## 3. Output-based questions
```js
console.log(typeof run); // undefined
var run = function() {};
```
Calling run before assignment would throw TypeError. With let or const, accessing the binding before initialization throws ReferenceError because of the temporal dead zone.

```js
function outer() {
  console.log(typeof inner); // function
  function inner() {}
}
outer();
```

## 4. Comparison
| Feature | Declaration | Expression |
|---|---|---|
| Initialization | Before scope execution | When expression executes |
| Name | Normally required | Optional |
| Callback position | Cannot appear directly as declaration | Can be passed directly |
| this (ordinary functions) | Call-site based | Call-site based |

## 5. Practical frontend use cases
Use declarations for standalone utilities and components; expressions are convenient for callbacks and configurable behavior.
```jsx
function Button({ onClick }) {
  return <button onClick={onClick}>Save</button>;
}
const handleClick = function() { console.log('Saved'); };
```
Neither form inherently improves React rendering performance. Functions created during rendering may have new identities on each render.

## Important Points to Remember
- Both ordinary function forms support closures and arguments.
- Block-level declarations are block-scoped in strict mode; legacy sloppy-mode behavior differs.
- Function expressions can be anonymous, but engines often infer names from assignments.
- Hoisting is not literal movement of source code.

## Common Follow-up Questions
**Are function expressions hoisted?** Their variable bindings follow var, let or const rules; the function value is created when evaluated.

**Can declarations be reassigned?** Usually yes; a const expression binding cannot be reassigned.

**Which is better?** Choose based on readability, scope and initialization requirements.
