# Promise Output Questions

## Overview
Track the new promise returned by each handler, and whether it fulfills or rejects.

Predict the output before reading each answer. Treat snippets as independent.

## 1. Predict the output
```js
Promise.resolve(1).then(x=>x+1).then(console.log);
```

**Answer and explanation:** 2. The returned value fulfills the next promise.

## 2. Predict the output
```js
Promise.resolve(1).then(x=>{x+1;}).then(console.log);
```

**Answer and explanation:** undefined. No return statement.

## 3. Predict the output
```js
Promise.reject("bad").catch(()=>42).then(console.log);
```

**Answer and explanation:** 42. catch recovers the chain.

## 4. Predict the output
```js
Promise.resolve(1).finally(()=>99).then(console.log);
```

**Answer and explanation:** 1. finally normally preserves the outcome.

## 5. Predict the output
```js
Promise.resolve(1).finally(()=>{throw Error("bad");}).catch(e=>console.log(e.message));
```

**Answer and explanation:** bad. finally failure overrides fulfillment.

## 6. Predict the output
```js
Promise.all([new Promise(r=>setTimeout(()=>r(1),20)),2]).then(console.log);
```

**Answer and explanation:** [1,2]. Results preserve input order.

## 7. Predict the output
```js
Promise.any([Promise.reject("a"),Promise.resolve("b")]).then(console.log);
```

**Answer and explanation:** b. any ignores rejection until all inputs reject.

## 8. Predict the output
```js
const p=Promise.resolve(1);
p.then(x=>x+1); p.then(console.log);
```

**Answer and explanation:** 1. Separate chains do not mutate p.
