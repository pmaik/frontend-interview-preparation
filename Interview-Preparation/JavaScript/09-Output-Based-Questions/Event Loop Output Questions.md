# Event Loop Output Questions

## Overview
Assume a browser, ordinary script execution and no unrelated queued work.

Predict the output before reading each answer. Treat snippets as independent.

## 1. Predict the output
```js
console.log(1);
setTimeout(()=>console.log(2),0);
Promise.resolve().then(()=>console.log(3));
console.log(4);
```

**Answer and explanation:** 1, 4, 3, 2. Synchronous code, microtask checkpoint, timer task.

## 2. Predict the output
```js
Promise.resolve().then(()=>{console.log("A"); queueMicrotask(()=>console.log("C"));});
queueMicrotask(()=>console.log("B"));
```

**Answer and explanation:** A, B, C. Newly queued microtasks go to the end.

## 3. Predict the output
```js
setTimeout(()=>{console.log("T1"); Promise.resolve().then(()=>console.log("P"));},0);
setTimeout(()=>console.log("T2"),0);
```

**Answer and explanation:** T1, P, T2. Microtasks drain after the first timer task.

## 4. Predict the output
```js
async function f(){console.log(1); await 0; console.log(2);}
f(); console.log(3);
```

**Answer and explanation:** 1, 3, 2. Await schedules a continuation.

## 5. Predict the output
```js
new Promise(r=>{console.log("executor");r();}).then(()=>console.log("then"));
console.log("end");
```

**Answer and explanation:** executor, end, then. The executor is synchronous.

## 6. Predict the output
```js
Promise.resolve().then(()=>console.log(1)).then(()=>console.log(2));
queueMicrotask(()=>console.log(3));
```

**Answer and explanation:** 1, 3, 2. The second reaction is queued after the first finishes.
