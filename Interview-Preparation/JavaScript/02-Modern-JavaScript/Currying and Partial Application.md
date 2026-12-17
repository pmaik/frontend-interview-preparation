# Currying and Partial Application

## Overview
Currying transforms a function that accepts multiple arguments into a sequence of functions that each accept one argument. Partial application fixes some arguments of a function and returns a new function that accepts the remaining arguments.

Both help create reusable, specialized functions, but currying changes the function's calling structure while partial application pre-fills arguments.

## 1. Currying
Normal function:
```js
function add(a, b, c) {
  return a + b + c;
}
add(1, 2, 3); // 6
```
Curried version:
```js
function curriedAdd(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}
curriedAdd(1)(2)(3); // 6
```
Arrow syntax:
```js
const add = a => b => c => a + b + c;
const addOne = add(1);
const addOneAndTwo = addOne(2);
addOneAndTwo(3); // 6
```

### How does it work?
Each invocation creates a function that captures the supplied argument through a closure. The final invocation has access to all captured arguments.

## 2. Partial application
```js
function multiply(a, b, c) {
  return a * b * c;
}
const multiplyByTwo = multiply.bind(null, 2);
multiplyByTwo(3, 4); // 24
```
Unlike strict currying, the returned function can accept multiple remaining arguments at once.

A reusable helper:
```js
function partial(fn, ...preset) {
  return function(...remaining) {
    return fn.apply(this, [...preset, ...remaining]);
  };
}
const add = (a, b, c) => a + b + c;
const addTen = partial(add, 10);
addTen(2, 3); // 15
```
This helper preserves the final call's this. bind fixes this as well as any preset arguments.

## 3. Generic curry implementation
```js
function curry(fn, arity = fn.length) {
  function collect(...args) {
    if (args.length >= arity) {
      return fn.apply(this, args);
    }
    return (...next) => collect.apply(this, [...args, ...next]);
  }
  return collect;
}
const sum = curry((a, b, c) => a + b + c);
sum(1)(2)(3); // 6
sum(1, 2)(3); // 6
sum(1)(2, 3); // 6
sum(1, 2, 3); // 6
```
This practical curry helper supports grouped arguments, unlike strict unary currying. It captures the receiver of the first call for subsequent calls. It does not implement placeholders.

### Limitations of fn.length
```js
function example(a, b = 10, ...rest) {}
console.log(example.length); // 1
```
Function length counts parameters before the first default parameter and excludes rest parameters. Supply explicit arity when necessary.

## 4. Practical frontend examples
### Reusable validation
```js
const minLength = min => value => value.length >= min;
const validatePassword = minLength(8);
validatePassword('abc'); // false
validatePassword('password123'); // true
```

### Configurable API client
```js
const createRequest = baseUrl => endpoint => options =>
  fetch(`${baseUrl}${endpoint}`, options);

const api = createRequest('/api');
const getUsers = api('/users');
getUsers({ method: 'GET' });
```
This separates stable configuration from request-specific arguments.

### React event handlers
```jsx
function UserList({ users, onSelect }) {
  const handleSelect = id => event => {
    onSelect(id);
  };
  return users.map(user => (
    <button key={user.id} onClick={handleSelect(user.id)}>
      {user.name}
    </button>
  ));
}
```
The first call creates the handler; the returned function runs on click. This is convenient but creates functions during render. It does not automatically optimize rendering.

## 5. Comparison
| Currying | Partial application |
|---|---|
| Converts multi-argument function to unary chain | Fixes some arguments |
| f(a)(b)(c) | partial(f, a)(b, c) |
| Usually one argument per stage in strict definition | Any number of remaining arguments |
| Useful for composition | Useful for specialized functions |

A curried function can be partially applied by calling only its first stages.

## Important Points to Remember
- Currying is not the same as recursion.
- Currying and partial application commonly use closures.
- bind can perform partial application but also fixes this.
- Currying does not inherently improve runtime performance.
- A generic curry implementation needs clear arity and receiver semantics.
- Prefer normal functions when staged configuration adds no readability benefit.

## Common Follow-up Questions
**What is the main difference?** Currying changes a multi-argument function into unary stages; partial application fixes some arguments.

**Is f(a)(b, c) strictly curried?** No. It is a staged or partially applied form, though practical curry helpers may support it.

**How does currying remember previous arguments?** Through closures.

**Can we curry a function with unlimited arguments?** We need an explicit termination rule, such as a final empty call or known arity.

**Is bind the same as currying?** No. It binds this and optionally pre-fills arguments.

**Why use currying in React?** It can create configurable handlers or validators, but it does not guarantee stable function references.
