# Promise.any() Polyfill

## 1. What does Promise.any() do?

`Promise.any()` takes an iterable of promises (or values) and returns a
promise that fulfills as soon as **the first input fulfills**.

It ignores rejections until every input has rejected. Only then does it
reject, with an **AggregateError** that holds all the rejection reasons.

## 2. Fulfillment and Rejection

-   **Fulfillment:** The first input that fulfills resolves the overall
    promise with that input's value. Later results are ignored.
-   **Rejection:** The overall promise rejects only when **all** inputs
    reject. The rejection value is an `AggregateError` whose `.errors`
    property is an array of the raw reasons, in **input order**.
-   **Empty input:** `Promise.any([])` rejects immediately with an
    `AggregateError` whose `.errors` is `[]`.

## 3. Implementation

``` javascript
function any(iterable) {
  return new Promise((resolve, reject) => {
    const promises = Array.from(iterable);
    const errors = new Array(promises.length);
    let rejectedCount = 0;

    const rejectAll = () => {
      const err = new AggregateError(errors, "All promises were rejected");
      err.errors = errors; // force correct value, even if constructor is non-standard
      reject(err);
    };

    if (promises.length === 0) {
      errors.length = 0;
      rejectAll();
      return;
    }

    promises.forEach((p, index) => {
      Promise.resolve(p).then(resolve, (reason) => {
        errors[index] = reason; // raw reason, keeps original order
        rejectedCount++;

        if (rejectedCount === promises.length) {
          rejectAll();
        }
      });
    });
  });
}
```

### Second Method (plain array rejection)

Use this only when the question or platform says "reject with an array
of errors" instead of an `AggregateError`.

``` javascript
function any(iterable) {
  return new Promise((resolve, reject) => {
    const promises = Array.from(iterable);
    const errors = new Array(promises.length);
    let rejectedCount = 0;

    if (promises.length === 0) {
      reject([]);
      return;
    }

    promises.forEach((p, index) => {
      Promise.resolve(p).then(resolve, (reason) => {
        errors[index] = reason;
        rejectedCount++;

        if (rejectedCount === promises.length) {
          reject(errors); // plain array, not AggregateError
        }
      });
    });
  });
}
```

### Common mistakes (keep these in mind)

``` javascript
// WRONG: this is the allSettled shape, not the any shape
errs[index] = { status: "rejected", reason };

// RIGHT: store only the raw reason
errors[index] = reason;
```

-   `Promise.any()` does **not** return `{ status, reason }` objects.
    That format belongs to `Promise.allSettled()`.
-   Do not reject with a raw array when the spec expects an
    `AggregateError`. Check `err instanceof AggregateError` and
    `err.errors`.
-   Use `.then(onFulfilled, onRejected)` instead of `.then().catch()`, so
    an error thrown inside the success handler is not counted as a
    rejection.
-   Use `Array.from(iterable)` because inputs can be a Set or generator,
    which have no `.length`.

## 4. Example and expected output

``` javascript
// 1. First fulfilled wins
any([Promise.reject("a"), Promise.resolve("b"), Promise.resolve("c")])
  .then(console.log);
// "b"

// 2. All rejected
any([Promise.reject("error1"), Promise.reject("error2"), Promise.reject("error3")])
  .catch((e) => console.log(e instanceof AggregateError, e.errors));
// true ["error1", "error2", "error3"]

// 3. Empty array
any([]).catch((e) => console.log(e.errors));
// []

// 4. Non-promise values and iterables
any(new Set([1, 2])).then(console.log);
// 1
```

## 5. Important interview points

-   Resolves with the **first fulfilled** input and ignores the rest.
-   Rejects only when **all** inputs reject.
-   Rejection value is an `AggregateError`, with reasons in `.errors`.
-   `.errors` keeps the original input order, not the completion order.
-   An empty input rejects with an `AggregateError` and `errors = []`.
-   Supports promises, thenables, and ordinary values.
-   If `AggregateError` is unavailable (older environments), create
    `new Error("All promises were rejected")` and attach
    `err.errors = errors`.
-   Always check what the question wants: `AggregateError` (native
    behavior) or a plain array of errors.

## 6. any vs race vs all vs allSettled

| Method | Resolves when | Rejects when |
| --- | --- | --- |
| `Promise.all` | all fulfill | the first one rejects (fail fast) |
| `Promise.race` | the first one settles with success | the first one settles with failure |
| `Promise.allSettled` | all settle | never |
| `Promise.any` | the first one fulfills | all reject (`AggregateError`) |