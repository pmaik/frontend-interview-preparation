# Closure Output Questions

## Overview
Closures retain access to lexical bindings, not necessarily snapshots of values.

Predict the output before reading each answer. Treat snippets as independent.

## 1. Predict the output
```js
function counter() { let n = 0; return () => ++n; }
const a = counter(), b = counter();
console.log(a(), a(), b());
```

**Answer and explanation:** 1 2 1. Each counter call creates its own lexical environment.

## 2. Predict the output
```js
for (var i=0;i<3;i++) setTimeout(() => console.log(i),0);
```

**Answer and explanation:** 3, 3, 3. All callbacks share the same var binding.

## 3. Predict the output
```js
for (let i=0;i<3;i++) setTimeout(() => console.log(i),0);
```

**Answer and explanation:** 0, 1, 2. Each iteration gets a separate binding.

## 4. Predict the output
```js
let x = 1;
const read = () => x;
x = 2;
console.log(read());
```

**Answer and explanation:** 2. The closure reads the current binding.

## 5. Predict the output
```js
const f = [];
for (var i=0;i<3;i++) { ((j) => f.push(() => j))(i); }
console.log(f.map(fn => fn()));
```

**Answer and explanation:** [0,1,2]. Each IIFE captures a separate parameter.

## 6. Predict the output
```js
function outer() { let n=0; return { inc:()=>++n, read:()=>n }; }
const c=outer(); c.inc(); console.log(c.read());
```

**Answer and explanation:** 1. Both functions share the same captured binding.
