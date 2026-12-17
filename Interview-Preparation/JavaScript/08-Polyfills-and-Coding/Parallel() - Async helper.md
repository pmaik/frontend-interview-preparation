This problem is related to [29. implement async helper - `sequence()`](https://bigfrontend.dev/problem/implement-async-helper-sequence).

You are asked to implement an async function helper, `parallel()` which works like `Promise.all()`. Different from `sequence()`, the async function doesn't wait for each other, rather they are all triggered together.

All async functions have following interface

``` javascript
type Callback = (error: Error, data: any) => void
 
type AsyncFunc = (   
	callback: Callback,   
	data: any) 
=> void
```

Your `parallel()` should **accept AsyncFunc array**, and return a new function which triggers its own callback when all async functions are done or an error occurs.

```javascript
function parallel(funcs) {
  const funcArr = Array.from(funcs);

  return (callback, data) => {
    const result = new Array(funcArr.length);
    let completed = 0;
    let isFinished = false;

    // Handle empty input
    if (funcArr.length === 0) {
      callback(undefined, []);
      return;
    }

    funcArr.forEach((func, index) => {
      func((error, res) => {
        // Ignore subsequent results or errors
        if (isFinished) return;

        // Handle the first error
        if (error) {
          isFinished = true;
          callback(error);
          return;
        }

        // Preserve the original input order
        result[index] = res;
        completed++;

        // Check if all functions have completed
        if (completed === funcArr.length) {
          isFinished = true;
          callback(undefined, result);
        }
      }, data);
    });
  };
}
```