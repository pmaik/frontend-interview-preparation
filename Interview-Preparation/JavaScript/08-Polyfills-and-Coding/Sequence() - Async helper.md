# sequence() Polyfill

## What is sequence()?

`sequence()` accepts an array of callback-based asynchronous functions and returns a function accepting a final callback and initial data. Each function starts only after the previous one reports success. Its output becomes the next function's input. On the first error, the final callback is invoked and remaining functions are not started.

The input functions follow the error-first callback interface `func(callback, data)`. They return `undefined` rather than returning their asynchronous result.

## Common example for all three approaches

```javascript
const asyncTimes2 = (callback, num) => {
  setTimeout(() => callback(undefined, num * 2), 100);
};

const run = sequence([asyncTimes2, asyncTimes2, asyncTimes2]);
run((error, data) => {
  if (error) {
    console.error(error);
    return;
  }
  console.log(data); // 80 after approximately 300 ms
}, 10);
```

Each approach below is an independent implementation of `sequence()`. Use one at a time.

## Approach 1 — Recursion (recommended)

### Implementation

```javascript
function sequence(funcs) {
  const funcArr = Array.from(funcs);

  return (callback, initialData) => {
    function executeNext(index, data) {
      // Base case: also handles empty input
      if (index === funcArr.length) {
        callback(undefined, data);
        return;
      }

      const func = funcArr[index];

      func((err, res) => {
        if (err) {
          callback(err, undefined);
          return;
        }

        executeNext(index + 1, res);
      }, data);
    }

    executeNext(0, initialData);
  };
}
```

### Correction to your implementation

Your original check `index === funcArr.length - 1` inside the callback works for a non-empty array. However, for an empty array, `funcArr[0]` is undefined and calling it throws a TypeError. Moving the termination check to the beginning of `executeNext()` handles both normal completion and empty input. The last successful callback advances the index to the array length.

### Step-by-step approach

1. Return a function accepting the final callback and initial data.
2. Create `executeNext(index, data)` to track the current function and its input.
3. Check the base case before accessing the array.
4. Execute the current function with an internal callback.
5. If it reports an error, invoke the final callback and return.
6. Otherwise, call `executeNext(index + 1, res)` inside the internal callback.
7. Start with `executeNext(0, initialData)`.

### Dry run

| Approximate time | Action | Data |
|---|---|---|
| 0 ms | executeNext(0, 10) starts async1 | 10 |
| 100 ms | async1 callback calls executeNext(1, 20) | 20 |
| 200 ms | async2 callback calls executeNext(2, 40) | 40 |
| 300 ms | async3 callback calls executeNext(3, 80) | 80 |
| 300 ms | Base case invokes callback(undefined, 80) | 80 |

The next function is triggered inside the previous function's callback, because that is where its actual result becomes available.

### Error and empty input handling

If async2 reports an error, its internal callback invokes the final callback and returns without calling executeNext again. async3 never starts. No isError flag is needed assuming each input calls its callback exactly once.

For `sequence([])`, executeNext(0, initialData) immediately reaches the base case and returns the initial data through the callback.

### Complexity and limitations

- Time: O(n), excluding internal work of the functions.
- Space: O(n) for the copied array; worst-case O(n) call stack for synchronously invoked callbacks. Truly asynchronous callbacks do not accumulate on the same stack.
- Assumes each function reports errors through its callback and calls it once.

### Interview explanation

I use a recursive helper to track the current index and data. Each successful callback triggers the next function with its result. An error stops the chain, and the base case reports the final result.

## Approach 2 — reduce() with Promises

### Why normal reduce() fails

```javascript
const result = funcs.reduce((acc, func) => {
  return func((error, res) => {
    return res;
  }, acc);
}, initialData);
```

The reducer runs synchronously. Returning res from the callback does not return it from func(). The accumulator becomes undefined and subsequent functions start too early.

### Step 1 — Promisify a callback-based function

```javascript
function promisify(func, data) {
  return new Promise((resolve, reject) => {
    func((error, res) => {
      if (error) {
        reject(error);
      } else {
        resolve(res);
      }
    }, data);
  });
}
```

The Promise stays pending until the callback reports success or failure. This connects callback results to Promise fulfillment and rejection.

### Step 2 — Accumulate Promises instead of values

```javascript
function sequence(funcs) {
  const funcArr = Array.from(funcs);

  return (callback, initialData) => {
    const result = funcArr.reduce((acc, func) => {
      return acc.then((data) => {
        return new Promise((resolve, reject) => {
          func((error, res) => {
            if (error) {
              reject(error);
            } else {
              resolve(res);
            }
          }, data);
        });
      });
    }, Promise.resolve(initialData));

    result.then(
      (res) => callback(undefined, res),
      (error) => callback(error)
    );
  };
}
```

### Step 3 — Construction phase

The initial accumulator is `p0 = Promise.resolve(10)`. Each iteration registers a `.then()` handler and returns a new Promise. No input function is invoked during reduction.

| Iteration | Accumulator | Current function | Returned accumulator |
|---|---|---|---|
| Initial | p0 (fulfilled with 10) | — | p0 |
| 1 | p0 | async1 | p1 = p0.then(handler1) |
| 2 | p1 | async2 | p2 = p1.then(handler2) |
| 3 | p2 | async3 | p3 = p2.then(handler3) |

After reduction, `result` is p3. The final `.then()` registers the success and error callbacks.

### Step 4 — Execution phase

```text
p0 fulfills with 10
  -> handler1 starts async1 with 10
  -> async1 callback resolves its Promise with 20
  -> p1 fulfills with 20
  -> handler2 starts async2 with 20
  -> async2 callback resolves its Promise with 40
  -> p2 fulfills with 40
  -> handler3 starts async3 with 40
  -> async3 callback resolves its Promise with 80
  -> p3 fulfills with 80
  -> callback(undefined, 80)
```

Each `.then()` waits for the previous Promise to fulfill. Returning the inner Promise is essential: it makes the next link wait for the actual callback result. `reduce()` itself does not wait; it constructs the chain synchronously.

### Error and empty input handling

If async2 reports an error, its inner Promise rejects. p2 rejects, the success handler for async3 is skipped, and the rejection propagates to the final error handler. No isError flag is necessary.

For an empty array, reduce returns Promise.resolve(initialData), and the final callback receives initialData in a microtask.

### Complexity and limitations

- Time: O(n) to construct and execute the chain, excluding internal work.
- Space: O(n) for the copied array and Promise chain.
- Promise handlers run in microtasks, so callback timing differs from the direct callback approaches.
- Promise resolution adopts thenable values, which can change behavior if input or output data itself is a Promise or thenable.
- Synchronous exceptions thrown by func inside the Promise executor become rejections; exceptions thrown later in unrelated asynchronous callbacks are not automatically caught.

### Interview explanation

I use reduce to build a Promise chain. Each accumulator is a Promise representing the previous operation. I wrap callback-based functions in Promises and return them from .then(), so the next operation waits for the previous result. Rejections skip remaining success handlers and reach the final error callback.

## Approach 3 — reduceRight() with callback composition

### Implementation

```javascript
function sequence(funcs) {
  const funcArr = Array.from(funcs);

  return (finalCallback, initialData) => {
    const compose = funcArr.reduceRight((accNext, func) => {
      return (error, data) => {
        if (error) {
          finalCallback(error);
          return;
        }

        func(accNext, data);
      };
    }, finalCallback);

    compose(undefined, initialData);
  };
}
```

### Example

```javascript
const asyncTimes2 = (callback, num) => {
  setTimeout(() => {
    callback(undefined, num * 2);
  }, 100);
};

const async1 = asyncTimes2;
const async2 = asyncTimes2;
const async3 = asyncTimes2;

const run = sequence([async1, async2, async3]);

run((error, data) => {
  if (error) {
    console.error(error);
    return;
  }
  console.log(data); // 80
}, 10);
```

### How reduceRight() works

`reduceRight()` traverses an array from right to left. Its accumulator can be a function, not just a number or object.

In this implementation:

- `accNext` is the accumulated callback that should execute next.
- `func` is the current asynchronous function.
- The initial accumulator is `finalCallback`.
- Each iteration returns a new wrapper function without executing it.

There are two separate phases: construction and execution.

### Phase 1 — Construct the callback chain

Input: `[async1, async2, async3]`.

#### First iteration

```javascript
// accNext = finalCallback
// func = async3

const wrapper3 = (error, data) => {
  if (error) {
    finalCallback(error);
    return;
  }
  async3(finalCallback, data);
};

// Reducer returns wrapper3
```

`wrapper3` becomes the next accumulator. No asynchronous function has started.

#### Second iteration

```javascript
// accNext = wrapper3
// func = async2

const wrapper2 = (error, data) => {
  if (error) {
    finalCallback(error);
    return;
  }
  async2(wrapper3, data);
};

// Reducer returns wrapper2
```

`wrapper2` remembers that `async2` must receive `wrapper3` as its callback.

#### Third iteration

```javascript
// accNext = wrapper2
// func = async1

const wrapper1 = (error, data) => {
  if (error) {
    finalCallback(error);
    return;
  }
  async1(wrapper2, data);
};

// Reducer returns wrapper1
```

All iterations are complete. Conceptually, `const compose = wrapper1`.

| Iteration | accNext | func | Returned accumulator |
|---|---|---|---|
| Initial | finalCallback | — | finalCallback |
| 1 | finalCallback | async3 | wrapper3 |
| 2 | wrapper3 | async2 | wrapper2 |
| 3 | wrapper2 | async1 | wrapper1 |

**Important:** No asynchronous functions have executed yet. We have only constructed the callback chain.

### Phase 2 — Execute the callback chain

Now call `compose(undefined, 10)`.

#### Step 1 — Execute async1

```javascript
wrapper1(undefined, 10);
// Internally calls async1(wrapper2, 10)
// After approximately 100 ms:
// wrapper2(undefined, 20)
```

#### Step 2 — Execute async2

```javascript
wrapper2(undefined, 20);
// Internally calls async2(wrapper3, 20)
// After another 100 ms:
// wrapper3(undefined, 40)
```

#### Step 3 — Execute async3

```javascript
wrapper3(undefined, 40);
// Internally calls async3(finalCallback, 40)
// After another 100 ms:
// finalCallback(undefined, 80)
```

These snippets describe the automatic execution flow; do not call the wrappers separately in the actual program.

| Approximate time | Operation | Input | Callback output |
|---|---|---|---|
| 0 ms | async1 starts | 10 | Pending |
| 100 ms | async1 completes; async2 starts | 20 | 20 from async1 |
| 200 ms | async2 completes; async3 starts | 40 | 40 from async2 |
| 300 ms | async3 completes | 40 | 80 |

Final output: `80`.

```text
compose(undefined, 10)
  -> wrapper1 -> async1(wrapper2, 10)
  -> wrapper2 -> async2(wrapper3, 20)
  -> wrapper3 -> async3(finalCallback, 40)
  -> finalCallback(undefined, 80)
```

The values 20, 40 and 80 are passed through callbacks, not returned by the asynchronous functions. For example, `async1(wrapper2, 10)` immediately returns `undefined` in this example.

### How error handling works

Suppose async2 fails. It invokes its callback, which is wrapper3:

```javascript
wrapper3(new Error("Something went wrong"));
```

Inside wrapper3, the error condition is true, so it calls `finalCallback(error)` and returns before executing async3. No remaining functions are started. A separate `isError` flag is unnecessary when every input function invokes its callback exactly once.

### How closures are used

Each reducer invocation creates a separate lexical environment. The returned wrapper remembers `func`, `accNext` and `finalCallback` even after reduceRight() finishes.

| Wrapper | Remembered func | Remembered accNext |
|---|---|---|
| wrapper1 | async1 | wrapper2 |
| wrapper2 | async2 | wrapper3 |
| wrapper3 | async3 | finalCallback |

### Empty array handling

When the array is empty, reduceRight() returns its initial accumulator, which is finalCallback. Therefore `compose(undefined, initialData)` directly invokes the final callback with the initial data. No separate empty-array check is required.

### Why the original reduce() approach fails

```javascript
const result = funcArr.reduce((acc, func) => {
  return func((error, res) => {
    return res;
  }, acc);
}, initialData);
```

- Returning from a callback does not return from its parent function.
- The accumulator receives the immediate return value of func(), not its callback result.
- reduce() does not wait for asynchronous callbacks.
- The correct reduceRight() approach accumulates wrapper functions rather than asynchronous results.

### Complexity and limitations

- Time complexity: O(n) to construct the chain and O(n) to execute it, excluding the internal work of the functions.
- Space complexity: O(n) for the copied array, wrappers and closures.
- Assumes each function invokes its callback exactly once and reports errors through the callback rather than throwing exceptions.
- A very long chain of synchronously completing callbacks may cause a stack overflow.

### Interview-ready explanation

I use reduceRight() to construct a callback chain from right to left, starting with the final callback. In each iteration, I return a wrapper that executes the current asynchronous function and passes the accumulated wrapper as its callback. Once the chain is constructed, I invoke the first wrapper with the initial data. Each successful callback triggers the next function with its result. If an error occurs, the final callback is invoked without starting the remaining functions.

## Key takeaway

**reduceRight() constructs the callback chain from right to left, but the actual asynchronous functions execute from left to right. The accumulator stores a wrapper function, not the result of an asynchronous operation.**


## Comparison of all three approaches

| Feature | Recursion | reduce + Promises | reduceRight |
|---|---|---|---|
| Execution mechanism | Recursive continuation | Promise chain | Callback composition |
| Accumulator | None | Promise | Wrapper function |
| Construction | On demand | Left to right | Right to left |
| Execution order | Left to right | Left to right | Left to right |
| Empty input | Base case | Initial Promise | Initial callback |
| Time | O(n) | O(n) | O(n) |
| Space (including copied array) | O(n) | O(n) | O(n) |

For interviews, start with recursion because it directly matches the callback interface. Present the other two as alternatives demonstrating Promise chaining and functional composition.
