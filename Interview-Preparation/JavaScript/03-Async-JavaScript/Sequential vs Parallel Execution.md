# Sequential vs Parallel Execution

## Overview
Sequential execution waits before starting the next operation. Concurrent execution starts independent operations without waiting. Actual parallelism depends on the runtime.

## How Does It Work? — Example
```js
// Dependent requests
const user = await getUser(id);
const orders = await getOrders(user.id);
// Independent requests
const [users, products] = await Promise.all([getUsers(), getProducts()]);
// Concurrent array processing
const results = await Promise.all(ids.map(id => getUser(id)));
```

## 1. Timing Example
If two independent network requests each take about one second, sequential waiting takes roughly two seconds. Starting both together may take roughly one second, subject to network and server limits.

## 2. Concurrency vs Parallelism
Concurrency means multiple operations are in progress during overlapping periods. Parallelism means work actually executes simultaneously. Browser I/O can overlap even though JavaScript callbacks execute on one main thread. Workers can provide actual parallel JavaScript execution.

## 3. Limited Concurrency
```js
async function mapLimit(items, limit, fn) {
  if (!Number.isInteger(limit) || limit < 1) throw new RangeError('Invalid limit');
  const results = new Array(items.length);
  let next = 0;
  async function worker() {
    while (next < items.length) {
      const i = next++;
      results[i] = await fn(items[i]);
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, worker));
  return results;
}
// await mapLimit(ids, 3, getUser);
```
At most three operations are active in the example. Results preserve input order. This simplified helper rejects on failure; other workers may continue. Production code may need cancellation or per-item error handling.

## 4. Common Mistake
```js
// Incorrect: forEach does not await callback promises
ids.forEach(async id => { await getUser(id); });
// Correct for independent requests
await Promise.all(ids.map(id => getUser(id)));
```

## Additional Interview Questions
**When should we avoid unlimited concurrency?** When APIs have rate limits, resources are constrained or the input is large.

**How can we handle partial failures?** Use allSettled or catch errors per operation.


## Important Points to Remember
Promise.all aggregates work started by function calls. Use for...of with await for sequential processing. forEach does not await async callbacks. Limit concurrency for large batches; use allSettled for partial failures.

## Common Follow-up Questions
Does Promise.all parallelize CPU-heavy JS? No, not on one thread.
