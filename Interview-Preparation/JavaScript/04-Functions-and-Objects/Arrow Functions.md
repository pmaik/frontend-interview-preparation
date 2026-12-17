# Arrow Functions

## Overview
Arrow functions provide shorter function syntax and use lexical this. Unlike ordinary functions, they do not create their own this or arguments binding. They are especially useful for callbacks that need to retain the surrounding receiver.

## 1. Syntax
```js
const add = (a, b) => a + b;
const square = n => n * n;
const createUser = name => ({ name });
const greet = name => {
  return `Hello ${name}`;
};
```
Expression bodies return automatically. Block bodies require return. Parentheses distinguish an object literal from a block.

## 2. Lexical this
```js
const user = {
  name: 'Aman',
  greet() {
    setTimeout(() => console.log(this.name), 100);
  }
};
user.greet(); // Aman
```
The arrow captures this from greet. An ordinary timer callback does not automatically retain that receiver.

## 3. Common mistake: object methods
```js
const user = {
  name: 'Aman',
  greet: () => this.name
};
```
The object literal does not create a lexical this scope. The arrow uses the surrounding this, not user. Depending on the environment, accessing this.name may return an unrelated value or throw.

## 4. call, apply and bind
```js
function make() { return () => this.id; }
const fn = make.call({ id: 1 });
fn.call({ id: 2 }); // 1
fn.bind({ id: 3 })(); // 1
```
These methods cannot change lexical this, although bind can pre-fill arguments.

## 5. Arguments and constructors
```js
const sum = (...args) => args.reduce((a, b) => a + b, 0);
```
Arrows have no own arguments object. They also cannot be called with new and cannot be generators.

## 6. Comparison
| Feature | Arrow | Ordinary function declaration/expression |
|---|---|---|
| this | Lexical | Call-site based |
| arguments | No own binding | Own binding |
| new | Not supported | Supported for ordinary non-async, non-generator functions |
| Implicit return | Supported | Not supported |

## 7. React use cases
```jsx
<button onClick={() => onSelect(id)}>Select</button>
```
An arrow defers invocation until the click. Passing onSelect(id) directly would invoke it during render. Inline arrows are not inherently a performance problem, but their identity changes on render and can affect memoized children.

## Important Points to Remember
- Arrow functions support closures and async syntax.
- They also capture super and new.target lexically where available.
- Class-field arrows retain instance this but create a function per instance.
- Arrows are not automatically faster than ordinary functions.

## Common Follow-up Questions
**Can bind change arrow this?** No.

**Why use arrows in array methods?** Concise callbacks and predictable lexical this.

**Can an arrow return an object implicitly?** Yes, wrap the object in parentheses.

**Do arrows have a prototype property?** They do not have the usual own constructor prototype property.
