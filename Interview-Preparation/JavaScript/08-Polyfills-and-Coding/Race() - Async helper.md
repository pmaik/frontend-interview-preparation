# Race - Polyfill

## What is race()?

`race()` works like `Promise.race()`, but accepts callback-based asynchronous functions. It triggers all functions without waiting for each other and invokes the final callback with the first success or error. Subsequent results and errors are ignored.

## Implementation

```javascript
function race(funcs) {
  const funcArr = Array.from(funcs);

  return (callback, data) => {
    let isFinished = false;

    funcArr.forEach((func) => {
      func((error, res) => {
        // Ignore subsequent results or errors
        if (isFinished) return;

        isFinished = true;

        if (error) {
          callback(error, undefined);
        } else {
          callback(undefined, res);
        }
      }, data);
    });
  };
}
```

## Approach

1. Return a new function accepting a final callback and initial data.
2. Initialize `isFinished` inside the returned function so each invocation has independent state.
3. Trigger all functions using `forEach()`, passing the same initial data.
4. Inside each callback, ignore the result if the race has already finished.
5. Set `isFinished = true` before invoking the final callback with the first result or error.

## Example

```javascript
const async1 = (callback) => {
  setTimeout(() => callback(undefined, 1), 300);
};

const async2 = (callback) => {
  setTimeout(() => callback(undefined, 2), 100);
};

const async3 = (callback) => {
  setTimeout(() => callback(undefined, 3), 200);
};

const first = race([async1, async2, async3]);

first((error, data) => {
  if (error) {
    console.error(error);
    return;
  }
  console.log(data); // 2
}, 1);
```

| Time (approx.) | Operation | Result |
| --- | --- | --- |
| 0 ms | All functions start | Pending |
| 100 ms | async2 completes | Final callback receives 2 |
| 200 ms | async3 completes | Ignored |
| 300 ms | async1 completes | Ignored |

If the first callback reports an error instead, the final callback receives that error. A later error cannot override an earlier success.

## Issues in the original implementation

- **Empty array:** Do not call the final callback with initial data. The question does not specify this edge case, so we follow `Promise.race([])`, which remains pending forever.
- **Outer `isFinished` check:** Remove the check before calling `func()`. If a function completes synchronously, that check prevents later functions from starting. Keep the check inside the callback to ignore later outcomes instead.
- Setting `isFinished` before calling the final callback is correct.

## Important interview points

- The first settlement wins, whether it is a success or an error.
- No result array or completion counter is needed.
- Remaining operations are not cancelled; their results are ignored.
- This implementation assumes errors are reported through callbacks, not thrown exceptions.
- Unlike native Promise handlers, the final callback may execute synchronously if an input invokes its callback synchronously.

## Complexity

- Time: O(n), excluding internal asynchronous work.
- Space: O(n), including the copied function array and callbacks.
