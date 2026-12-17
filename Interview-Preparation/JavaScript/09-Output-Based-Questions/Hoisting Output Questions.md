# Hoisting Output Questions

## Overview
Declarations are processed before execution, but initialization rules differ.

Predict the output before reading each answer. Treat snippets as independent.

## 1. Predict the output
```js
console.log(a);
var a = 10;
```

**Answer and explanation:** undefined. The var binding is initialized to undefined before execution; assignment happens later.

## 2. Predict the output
```js
console.log(a);
let a = 10;
```

**Answer and explanation:** ReferenceError. The lexical binding is in the temporal dead zone.

## 3. Predict the output
```js
say();
function say() { console.log("Hi"); }
```

**Answer and explanation:** Hi. Function declarations are initialized before execution.

## 4. Predict the output
```js
run();
var run = () => 1;
```

**Answer and explanation:** TypeError. run exists but is undefined at the call.

## 5. Predict the output
```js
let x = 1;
{ console.log(x); let x = 2; }
```

**Answer and explanation:** ReferenceError. The inner binding shadows the outer one even before initialization.

## 6. Predict the output
```js
console.log(typeof missing);
```

**Answer and explanation:** undefined (the string). An undeclared identifier is special with typeof.

## 7. Predict the output
```js
console.log(typeof x);
const x = 1;
```

**Answer and explanation:** ReferenceError. typeof does not bypass the TDZ.
