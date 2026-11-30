# Promise.allSettled() Polyfill

## 1. What does Promise.allSettled() do?

`Promise.allSettled()` takes an iterable of promises (or values) and
returns a promise that fulfills after every input has settled.

A promise is **settled** when it is either fulfilled or rejected.

The output contains one result object for each input, in the **same
order as the input**, regardless of completion order.

## 2. Fulfillment and Rejection

-   **Fulfillment:** When an input promise fulfills, its result is
    stored as `{ status: "fulfilled", value: ... }`.
-   **Rejection:** When an input promise rejects, its reason is stored
    as `{ status: "rejected", reason: ... }`. One rejected input does
    not reject the overall `Promise.allSettled()` result.

## 3. implementation

``` javascript
function allSettled(promises) {
  return new Promise((resolve) => {
    const items = Array.from(promises);
    const result = new Array(items.length);
    let completed = 0;

    if (items.length === 0) {
      resolve(result);
      return;
    }

    items.forEach((promise, index) => {
      Promise.resolve(promise).then(
        (value) => {
          result[index] = {
            status: "fulfilled",
            value
          };
        },
        (reason) => {
          result[index] = {
            status: "rejected",
            reason
          };
        }
      ).then(() => {
        completed++;

        if (completed === items.length) {
          resolve(result);
        }
      });
    });
  });
}
```

### Second Method
``` javascript

function allSettled(promises) {
  return new Promise((resolve, reject) => {
      let result = new Array(promises.length);
      let completed = 0;

      if(promises.length === 0){
        resolve(result);
        return;
      }

      promises.forEach((pr, index) => {
        Promise.resolve(pr)
          .then((res) => {
            result[index] = {
              status: 'fulfilled',
              value: res
            };
            completed++;
          })
          .catch((err) => {
            result[index] = {
              status: 'rejected',
              reason: err
            };
            completed++;
          })
          .finally(() => {
            if(completed === promises.length){
              resolve(result);
            }
          })
      })
  })
}
``` 


`Promise.allSettled()` does not return raw values and errors. Each
result must be an object:

``` javascript
// Fulfilled
{ status: "fulfilled", value: res }

// Rejected
{ status: "rejected", reason: err }
```


Keep this check in the corrected implementation.

## 4. Example and expected output

``` javascript
const p1 = Promise.resolve(10);
const p2 = Promise.reject("Something went wrong");
const p3 = 30;

allSettled([p1, p2, p3]).then(console.log);
```

Expected output:

``` javascript
[
  { status: "fulfilled", value: 10 },
  { status: "rejected", reason: "Something went wrong" },
  { status: "fulfilled", value: 30 }
]
```

## 5. Important interview points

-   Waits until **all** input promises settle (fulfill or reject).
-   The returned promise fulfills with an array of outcome objects.
-   A rejected input does not reject the overall result.
-   Preserves the original input order.
-   Supports promises, thenables, and ordinary values.
-   An empty input fulfills with `[]`.
-   Unlike `Promise.all()`, it does not fail fast.

## 6. Quick comparison: Promise.all() vs Promise.allSettled()

  -----------------------------------------------------------------------
  Behavior                Promise.all()           Promise.allSettled()
  ----------------------- ----------------------- -----------------------
  Waits for               All to fulfill, or      Every input to settle
                          first rejection         

  On input rejection      Rejects                 Records rejection in
                                                  the result

  Output for success      Array of values         Array of outcome
                                                  objects

  Preserves input order   Yes                     Yes

  Empty input             Fulfills with `[]`      Fulfills with `[]`
  -----------------------------------------------------------------------
