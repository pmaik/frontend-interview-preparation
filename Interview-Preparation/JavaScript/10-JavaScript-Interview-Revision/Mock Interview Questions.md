# Mock Interview Questions

## Format
Practice aloud for 45–60 minutes. Answer first without reading the hints. Explain trade-offs and give examples from frontend work.

## Round 1: Core (10 minutes)
1. Explain execution context, hoisting and TDZ. Hint: distinguish creation and initialization.
2. Explain closures using a counter and a practical debounce example. Hint: lexical bindings.
3. Compare arrow and ordinary functions. Hint: this, arguments, constructors.
4. Explain prototype lookup and class inheritance. Hint: own properties and prototype chain.
5. Explain shallow copy and deep clone. Hint: nested references and structuredClone limitations.

## Round 2: Async (15 minutes)
1. Predict the output:
```js
console.log('A');
setTimeout(()=>console.log('B'),0);
Promise.resolve().then(()=>console.log('C'));
console.log('D');
```
Answer: A, D, C, B. Explain task and microtask ordering.
2. Implement Promise.all. Expected: normalize inputs, preserve order, count completions, reject early, handle empty input.
3. Compare all, allSettled, race and any. Give a practical scenario for each.
4. Explain sequential vs concurrent API requests and concurrency limits.
5. How would you prevent stale search results? Expected: debounce, cancellation and latest-request guard.

## Round 3: Browser and performance (15 minutes)
1. Explain event delegation and target/currentTarget.
2. Diagnose a CORS failure where Postman succeeds. Expected: inspect preflight and actual response headers.
3. Compare cookies and Web Storage, including XSS and CSRF risks.
4. Explain layout thrashing and how to avoid it.
5. When would you use a Web Worker or Service Worker?
6. Diagnose a memory leak in a dashboard after navigating repeatedly. Expected: heap snapshots, retaining paths, cleanup.

## Round 4: Coding (15 minutes)
- Implement debounce with cancel support. Test repeated calls and receiver preservation.
- Implement a simplified Array.reduce. Test empty arrays, initial values and holes.
- Implement a concurrency-limited request runner. Preserve result order and explain failure policy.

## Self-assessment
Score each answer from 0 to 2: 0 = unable, 1 = partially correct, 2 = correct with example and limitation. Repeat weak topics using the detailed notes. For coding, verify correctness before optimizing.
