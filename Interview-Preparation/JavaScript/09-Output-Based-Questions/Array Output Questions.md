# Array Output Questions

## Overview
Watch mutation, callback arguments, sparse arrays and reference identity.

Predict the output before reading each answer. Treat snippets as independent.

## 1. Predict the output
```js
console.log(["1","2","3"].map(parseInt));
```

**Answer and explanation:** [1, NaN, NaN]. map passes index as radix; radix 1 is invalid and 3 is invalid in base 2.

## 2. Predict the output
```js
console.log([10,2,1].sort());
```

**Answer and explanation:** [1,10,2]. Default sort compares string representations.

## 3. Predict the output
```js
const a=[1,2,3]; const b=a.splice(1,1); console.log(a,b);
```

**Answer and explanation:** [1,3] [2]. splice mutates and returns removed elements.

## 4. Predict the output
```js
console.log([1,,3].map(x=>x*2));
```

**Answer and explanation:** [2, empty, 6]. map skips absent indices and preserves holes.

## 5. Predict the output
```js
console.log([].every(Boolean), [].some(Boolean));
```

**Answer and explanation:** true false. No counterexample exists for every; no match exists for some.

## 6. Predict the output
```js
console.log([].reduce((a,b)=>a+b));
```

**Answer and explanation:** TypeError. Empty array without initial accumulator.

## 7. Predict the output
```js
const a=[{x:1}]; const b=[...a]; b[0].x=2; console.log(a[0].x);
```

**Answer and explanation:** 2. Spread copies references shallowly.

## 8. Predict the output
```js
console.log([1,2].map(async x=>x*2));
```

**Answer and explanation:** An array of promises, not [2,4]. Await Promise.all to obtain values.
