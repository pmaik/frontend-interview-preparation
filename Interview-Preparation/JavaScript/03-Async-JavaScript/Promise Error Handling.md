# Promise Error Handling

## Overview
Rejections propagate through a chain until handled. catch(fn) is equivalent to then(undefined, fn).

## How Does It Work? — Example
```js
fetch("/api/users")
  .then(r => {
    if (!r.ok) throw new Error("HTTP error");
    return r.json();
  })
  .catch(err => { console.error(err); return []; })
  .finally(() => console.log("Finished"));
```

## 1. Error Propagation
```js
Promise.resolve(1)
  .then(() => { throw new Error('Invalid'); })
  .then(() => console.log('Skipped'))
  .catch(error => console.log(error.message))
  .then(() => console.log('Recovered'));
// Invalid, Recovered
```
A thrown exception becomes a rejection of the promise returned by then. A catch that returns normally recovers the chain.

## 2. Two-argument then vs catch
```js
Promise.resolve().then(
  () => { throw new Error('Handler failed'); },
  error => console.log('Not called', error)
).catch(error => console.log(error.message));
```
The rejection handler in the same then only handles rejection of the input promise, not errors thrown by its sibling fulfillment handler.

## 3. finally Semantics
```js
Promise.resolve(5).finally(() => 99).then(console.log); // 5
Promise.resolve(5).finally(() => {
  throw new Error('Cleanup failed');
}).catch(error => console.log(error.message));
```
A successful finally does not replace the original value. It waits for a returned promise, and a cleanup failure can override the original outcome.

## 4. Practical React Example
```jsx
async function handleSave() {
  setSaving(true);
  setError(null);
  try {
    await saveUser(form);
  } catch (error) {
    setError(error.message);
  } finally {
    setSaving(false);
  }
}
```
This assumes saveUser rejects on failure. Prevent duplicate submissions or handle overlapping requests explicitly.

## Additional Interview Questions
**Can try/catch catch a rejected promise without await?** Not a later rejection. Await it or attach catch.

**Should we swallow all errors?** No. Recover only when a meaningful fallback exists; otherwise propagate or report the error.


## Important Points to Remember
Returning a value from catch recovers the chain. Throwing keeps it rejected. finally normally preserves the outcome unless it throws or returns a rejected promise. fetch does not reject merely for HTTP errors. A detached timer exception is not caught by the promise chain.

## Common Follow-up Questions
Why prefer then(success).catch(failure) over then(success, failure)? The former also catches errors thrown by success.
