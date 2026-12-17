# Promise Polyfills

## Overview
Interview implementations normalize values with Promise.resolve and track completions. These are simplified helpers, not full specification-compliant polyfills.

## How Does It Work? — Example
```js
function all(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    const results = [];
    let left = items.length;
    if (!left) return resolve([]);
    items.forEach((item, i) => {
      Promise.resolve(item).then(value => {
        results[i] = value;
        if (--left === 0) resolve(results);
      }, reject);
    });
  });
}

function allSettled(iterable) {
  return new Promise(resolve => {
    resolve(all(Array.from(iterable, item => Promise.resolve(item).then(
      value => ({status: "fulfilled", value}),
      reason => ({status: "rejected", reason})
    ))));
  });
}

function race(iterable) {
  return new Promise((resolve, reject) => {
    for (const item of iterable) Promise.resolve(item).then(resolve, reject);
  });
}

function any(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable), errors = [];
    let left = items.length;
    if (!left) return reject(new AggregateError([]));
    items.forEach((item, i) => Promise.resolve(item).then(resolve, err => {
      errors[i] = err;
      if (--left === 0) reject(new AggregateError(errors));
    }));
  });
}
```

## 1. Implementation Strategy
For all and any, maintain a remaining counter and store results or errors by input index. Decrement only when the relevant input settles. Do not resolve merely because the last index completed.

For allSettled, convert every rejection into a fulfilled status object, then aggregate those objects. For race, forward every settlement to the outer promise; its first resolution wins.

## 2. Test Cases for the Helpers Above
```js
const delayed = (value, ms) => new Promise(resolve => setTimeout(() => resolve(value), ms));
all([delayed('A', 50), 'B']).then(console.log); // ['A', 'B']
all([]).then(console.log); // []
all([Promise.reject('error'), 1]).catch(console.log); // error
allSettled([1, Promise.reject('bad')]).then(console.log);
any([Promise.reject('bad'), 2]).then(console.log); // 2
any([]).catch(error => console.log(error.name)); // AggregateError
```

## 3. Common Bugs
- Calling resolve inside the loop before every input finishes.
- Using push instead of index assignment, which loses input order.
- Checking `i === length - 1` instead of tracking completions.
- Forgetting empty inputs or ordinary non-promise values.
- Using finally to count successful results without handling rejection.

## 4. Custom Promise Class: Design Checklist
A custom Promise class is a separate interview problem. Start with pending state, stored outcome and a queue of reactions. Implement one-time settlement, then schedule reactions using queueMicrotask. Each then must return a new promise. Resolve that new promise with the handler's return value, reject it if the handler throws, and handle thenables and self-resolution. Implement catch as then(undefined, handler), and finally with outcome preservation.

The combinator helpers above use native Promise deliberately; they are not a replacement for the Promise constructor.

## Additional Interview Questions
**Why does race need no counter?** Any first settlement determines its outcome.

**Why normalize with Promise.resolve?** It supports ordinary values and thenables in addition to native promises.

**What is the space complexity of all?** O(n) for stored results and input bookkeeping, excluding the underlying operations.


## Important Points to Remember
Test empty inputs, ordinary values, out-of-order completion and rejection. Array.from accepts array-like inputs unlike native combinators and eagerly consumes iterables. A custom Promise class also needs reaction queues, microtask scheduling, chaining, thenable adoption and self-resolution checks.

## Common Follow-up Questions
Why use indexes instead of push? Preserve input order. Why count completions? The last input may finish first.
