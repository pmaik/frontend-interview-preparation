# setTimeout and setInterval

## Overview
setTimeout schedules a callback once after a minimum delay; setInterval schedules repeated callbacks. Neither guarantees exact timing.

## How Does It Work? — Example
```js
const id = setTimeout(() => console.log("Once"), 1000);
clearTimeout(id);
const interval = setInterval(() => console.log("Repeat"), 1000);
clearInterval(interval);
// React cleanup
useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000);
  return () => clearInterval(id);
}, []);
```

## Timer Drift and Delay
A timer delay is a minimum waiting period, not a deadline. Busy JavaScript, background throttling and browser scheduling can postpone execution. For a countdown, calculate remaining time from an absolute deadline rather than subtracting one second per callback.

```js
const deadline = Date.now() + 10000;
const id = setInterval(() => {
  const remaining = Math.max(0, deadline - Date.now());
  console.log(Math.ceil(remaining / 1000));
  if (remaining === 0) clearInterval(id);
}, 1000);
```

## Common Closure Question
```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0);
// 3, 3, 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j), 0);
// 0, 1, 2
```
var shares one binding; let creates a separate binding for each iteration.


## Important Points to Remember
Zero delay is not immediate. Browsers clamp nested timers and throttle background tabs. Async interval requests may overlap; recursive timeout scheduled after each request completes avoids this. Browser clearTimeout and clearInterval share an ID pool; use matching functions for clarity.

## Common Follow-up Questions
Can a timer interrupt busy synchronous code? No.
