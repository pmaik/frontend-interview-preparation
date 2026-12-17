# Common Interview Mistakes

## Core language
| Incorrect statement | Better explanation |
|---|---|
| let is not hoisted | Binding exists but is uninitialized in TDZ |
| const makes objects immutable | It prevents reassignment |
| Objects are passed by reference | Object reference values are passed by value |
| Arrow functions bind this to the object | They capture lexical this |
| Closures copy variables | They retain access to bindings |
| Spread deep clones | It copies shallowly |

## Async mistakes
```js
// Incorrect: does not wait for callbacks
await ids.forEach(async id => await load(id));
// Correct for independent operations
await Promise.all(ids.map(id => load(id)));
```
Do not say promises run on a separate thread. The executor is synchronous; the host handles underlying asynchronous work. Promise.all does not cancel other operations on rejection.

```js
// Incorrect: missing return
fetch('/api/users').then(r => { r.json(); });
// Correct
fetch('/api/users').then(r => r.json());
```
Fetch does not reject for every HTTP error; check response.ok.

## Arrays and browser mistakes
- Default sort is string-based; use `(a,b)=>a-b` for numeric ascending order.
- splice mutates; slice does not.
- stopPropagation does not cancel default actions.
- no-cors does not grant access to cross-origin responses.
- localStorage is not secure credential storage against XSS.
- A zero-delay timer is not immediate.
- Removing a DOM node does not guarantee garbage collection.

## React mistakes
- Do not mutate state directly; create new references for changed data.
- Do not run network requests or external mutations during render.
- Clean up subscriptions, timers and obsolete requests.
- Memoization is a performance optimization, not a correctness guarantee.

## Coding interview checklist
Clarify input constraints, explain approach, handle empty inputs and errors, preserve order where required, test edge cases, and state time/space complexity. Label simplified polyfills honestly; native implementations have additional specification requirements.
