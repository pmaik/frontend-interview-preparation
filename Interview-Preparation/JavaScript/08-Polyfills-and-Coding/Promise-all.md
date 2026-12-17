# Promise.all() Polyfill

## 1. What is Promise.all()?

Promise.all() takes an array of promises and resolves when all promises are fulfilled.

## Fulfillment and Rejection

- **Fulfillment:** Resolves when all input promises succeed, returning results in the same order as the input.
- **Rejection:** Immediately rejects when any input promise fails, returning the first rejection reason.

## 2. Implementation

```javascript
function all(promises) {
  return new Promise((resolve, reject) => {
    const result = [];
    let completed = 0;

    if (promises.length === 0) {
      resolve(result);
      return;
    }

    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then((res) => {
          result[index] = res;
          completed++;

          if (completed === promises.length) {
            resolve(result);
          }
        })
        .catch(reject);
    });
  });
}