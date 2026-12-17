# WeakMap and WeakSet

## Overview
WeakMap and WeakSet hold keys or members weakly. Storing an object in them does not by itself prevent garbage collection when the object is no longer reachable elsewhere. WeakMap stores key-value pairs; WeakSet stores unique members.

## Syntax and Examples
```js
const metadata = new WeakMap();
let element = { id: 1 };
metadata.set(element, { clicked: true });
metadata.get(element); // { clicked: true }
element = null;
// The former object may now be garbage-collected.
```
```js
const visited = new WeakSet();
const node = {};
visited.add(node);
visited.has(node); // true
visited.delete(node);
```

## Comparison
| Feature | Map / Set | WeakMap / WeakSet |
|---|---|---|
| Keys / members | Any value | Objects and non-registered symbols in modern JS |
| References | Strong | Weak for keys / members |
| Iteration | Yes | No |
| size | Yes | No |
| clear() | Yes | No |

WeakMap values can be any type.

## Practical Use Cases
```js
const cache = new WeakMap();
function getFullName(user) {
  if (!cache.has(user)) {
    cache.set(user, `${user.first} ${user.last}`);
  }
  return cache.get(user);
}
```
This assumes the relevant user properties do not change, or that entries are invalidated when they do. Other uses include DOM metadata and tracking processed objects.

## Important Points to Remember
- Garbage collection is nondeterministic.
- No iteration or size because collection behavior must not expose garbage collection timing.
- Registered symbols from Symbol.for are not eligible weak keys.
- Older runtimes may support only objects.
- Weak collections do not prevent all memory leaks.
- WeakMap supports get, set, has, delete; WeakSet supports add, has, delete.

## Common Follow-up Questions
**Why can't we iterate over WeakMap?** It would expose whether unreachable keys have been collected.

**Can strings be WeakMap keys?** No.

**When use WeakMap instead of Map?** When metadata or caches should not keep associated objects alive.

**Does setting a variable to null immediately remove its entry?** No. It depends on reachability and garbage collector scheduling.
