# Scope Output Questions

## Overview
Lexical scope depends on where code is defined, not where it is called.

Predict the output before reading each answer. Treat snippets as independent.

## 1. Predict the output
```js
let x=1; function f(){return x;} function g(){let x=2;return f();} console.log(g());
```

**Answer and explanation:** 1. f resolves x in its definition environment.

## 2. Predict the output
```js
if(true){var a=1;let b=2;} console.log(a); console.log(b);
```

**Answer and explanation:** 1 then ReferenceError. var is not block scoped; let is.

## 3. Predict the output
```js
let x=1; {let x=2; console.log(x);} console.log(x);
```

**Answer and explanation:** 2 then 1. Inner binding shadows outer binding.

## 4. Predict the output
```js
const obj={x:1}; obj.x=2; console.log(obj.x);
```

**Answer and explanation:** 2. const prevents rebinding, not mutation.

## 5. Predict the output
```js
function f(a=1,b=a+1){return b;} console.log(f());
```

**Answer and explanation:** 2. Earlier parameters are available to later defaults.

## 6. Predict the output
```js
function f(a=b,b=2){return a;} console.log(f());
```

**Answer and explanation:** ReferenceError. b is not initialized when a’s default runs.
