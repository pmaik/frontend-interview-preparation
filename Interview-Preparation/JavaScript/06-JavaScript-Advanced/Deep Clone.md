# Deep Clone

## Overview
A deep clone creates an independent copy of nested data, while a shallow copy only duplicates the outer container. Deep cloning is useful when independent mutable data is required, but immutable updates often need only changed branches copied.

## 1. Shallow copy
```js
const user = { address: { city: 'Delhi' } };
const copy = {...user};
copy.address.city = 'Mumbai';
// user.address.city is also Mumbai
```
## 2. structuredClone
```js
const original = { date: new Date(), map: new Map([['x',1]]) };
original.self = original;
const cloned = structuredClone(original);
cloned.self === cloned; // true
```
Supports cycles, Date, Map, Set, typed arrays and many platform types. Functions and DOM nodes cannot be cloned. Custom prototypes, property descriptors and accessors are not generally preserved. Transferable buffers can be transferred instead of copied, detaching the original buffer.

## 3. JSON approach
```js
const copy = JSON.parse(JSON.stringify(data));
```
Suitable only for JSON-compatible data. Loses undefined, functions and symbol properties, converts Date to string, converts NaN/Infinity to null, and throws for cycles or BigInt.

## 4. Interview implementation
```js
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== 'object') return value;
  if (seen.has(value)) return seen.get(value);
  let copy;
  if (value instanceof Date) {
    copy = new Date(value.getTime()); seen.set(value, copy); return copy;
  }
  if (value instanceof Map) {
    copy = new Map(); seen.set(value, copy);
    for (const [k,v] of value) copy.set(deepClone(k, seen), deepClone(v, seen));
    return copy;
  }
  if (value instanceof Set) {
    copy = new Set(); seen.set(value, copy);
    for (const v of value) copy.add(deepClone(v, seen));
    return copy;
  }
  if (!Array.isArray(value) && ![Object.prototype, null].includes(Object.getPrototypeOf(value))) {
    throw new TypeError('Unsupported object type');
  }
  copy = Array.isArray(value) ? new Array(value.length) : Object.create(Object.getPrototypeOf(value));
  seen.set(value, copy);
  for (const key of Reflect.ownKeys(value)) {
    const desc = Object.getOwnPropertyDescriptor(value, key);
    if ('value' in desc) desc.value = deepClone(desc.value, seen);
    Object.defineProperty(copy, key, desc);
  }
  return copy;
}
```
This educational version handles ordinary objects, arrays, cycles and selected built-ins. Functions and accessor functions remain shared; custom properties on Date/Map/Set and other built-ins are not handled. It is not a universal clone.

## 5. React state
```js
setUser(prev => ({...prev, address: {...prev.address, city: 'Delhi'}}));
```
Structural sharing is usually preferable to cloning the entire state tree because unchanged references remain stable.

## Common Follow-up Questions
**Why use WeakMap?** To preserve repeated references and avoid infinite recursion for cycles.

**Does Object.assign deep-clone?** No.

**Complexity?** Typically O(V+E) traversal and O(V+E) output space for a supported object graph, plus recursion stack.
