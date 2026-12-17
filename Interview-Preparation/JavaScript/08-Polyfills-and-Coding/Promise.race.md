# Promise.race() Polyfill

## 1. What does Promise.race() do?

`Promise.race()` takes an iterable of promises (or values) and returns a
promise that **settles as soon as the first input settles**, with the
same outcome (fulfilled or rejected) as that first input.

It does not care whether the first result is a success or a failure. The
fastest one wins.

## 2. Fulfillment and Rejection

-   **Fulfillment:** If the first input to settle fulfills, the overall
    promise fulfills with that value.
-   **Rejection:** If the first input to settle rejects, the overall
    promise rejects with that reason.
-   **Empty array case** The promise stays pending forever.
-   **Later results are ignored.** A promise can only settle once, so
    calling `resolve` or `reject` again has no effect.

## 3. Implementation

``` javascript
function race(promises) {
  return new Promise((resolve, reject) => {
    const iterablePromise = Array.from(promises);

    iterablePromise.forEach((pr) => {
      Promise.resolve(pr).then(resolve, reject);
    });
  });
}
```

### How it works

-   `Array.from(promises)` supports any iterable (Array, Set,
    generator), not just arrays.
-   `Promise.resolve(pr)` wraps ordinary values and thenables so every
    input can use `.then`.
-   `.then(resolve, reject)` hands the outcome of each input straight to
    the outer promise. Whichever input settles first calls `resolve` or
    `reject` first, and every later call is ignored.
-   There is no counter and no result array, because only the first
    outcome matters.

## 4. Empty array case

``` javascript
race([]).then(console.log).catch(console.log);
// Nothing is ever printed. The promise stays pending forever.
```

**Why?** `forEach` over an empty array runs zero times, so neither
`resolve` nor `reject` is ever called. The returned promise never
settles.

This matches the native behavior: `Promise.race([])` returns a promise
that is **forever pending**.

Compare with the other methods:

| Method | `[]` result |
| --- | --- |
| `Promise.all([])` | fulfills with `[]` |
| `Promise.allSettled([])` | fulfills with `[]` |
| `Promise.any([])` | rejects with `AggregateError` (`errors = []`) |
| `Promise.race([])` | **pending forever** |

Do **not** add a special case like `resolve([])` or `reject(...)` for
the empty array. That would break the native behavior, and an
interviewer may be checking for exactly this.

## 5. Examples and expected output

``` javascript
const slow = new Promise((res) => setTimeout(res, 300, "slow"));
const fast = new Promise((res) => setTimeout(res, 100, "fast"));

// 1. Fastest fulfillment wins
race([slow, fast]).then(console.log);
// "fast"
```

``` javascript
// 2. A fast rejection beats a slow fulfillment
const failFast = new Promise((_, rej) => setTimeout(rej, 100, "error"));
const succeedSlow = new Promise((res) => setTimeout(res, 300, "ok"));

race([failFast, succeedSlow])
  .then(console.log)
  .catch((e) => console.log("rejected:", e));
// "rejected: error"
```

``` javascript
// 3. Ordinary values: the first one in the list wins
race([1, 2, 3]).then(console.log);
// 1
```

``` javascript
// 4. Iterables work too
race(new Set([Promise.resolve("a"), Promise.resolve("b")])).then(console.log);
// "a"
```

``` javascript
// 5. Real use case: timeout for a request
function withTimeout(promise, ms) {
  const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error("Timed out")), ms)
  );
  return race([promise, timeout]);
}
```

## 6. Important interview points

-   Settles with the **first settled** input, whether it fulfills or
    rejects.
-   A rejection is not skipped. This is the key difference from
    `Promise.any()`.
-   An empty input returns a promise that **never settles**.
-   Supports promises, thenables, and ordinary values.
-   If several inputs are already settled (for example plain values), the
    one that appears **first in the iterable** wins, because the
    `.then` callbacks run in order.
-   The losing promises are not cancelled. They still run, their results
    are just ignored.
-   Common use cases: request timeouts, and picking the fastest of
    several servers.

## 7. race vs any vs all vs allSettled

| Method | Resolves when | Rejects when |
| --- | --- | --- |
| `Promise.race` | the first one settles with success | the first one settles with failure |
| `Promise.any` | the first one fulfills | all reject (`AggregateError`) |
| `Promise.all` | all fulfill | the first one rejects (fail fast) |
| `Promise.allSettled` | all settle | never |