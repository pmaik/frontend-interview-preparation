# Object freeze seal preventExtensions

## Overview
Object.preventExtensions, Object.seal and Object.freeze restrict object modifications at different levels. They modify and return the original object, rather than creating a copy. Their restrictions are shallow.

## 1. Comparison
| Operation | preventExtensions | seal | freeze |
|---|---|---|---|
| Add own property | No | No | No |
| Delete configurable own property | Yes | No | No |
| Update writable data property | Yes | Yes | No |
| Reconfigure properties | If descriptor allows | Restricted | Restricted |

## 2. preventExtensions
```js
const obj = Object.preventExtensions({ x: 1 });
obj.x = 2; // allowed
delete obj.x; // allowed
Object.isExtensible(obj); // false
```
New own properties cannot be added, even after deleting an existing property.

## 3. seal
```js
const obj = Object.seal({ x: 1 });
obj.x = 2; // allowed
Object.getOwnPropertyDescriptor(obj, 'x');
// { value: 2, writable: true, enumerable: true, configurable: false }
```
All own properties become non-configurable, preventing deletion and most descriptor changes.

## 4. freeze
```js
const obj = Object.freeze({ x: 1, nested: { y: 2 } });
obj.nested.y = 3; // allowed
Object.isFrozen(obj); // true
```
Freeze additionally makes own data properties non-writable. It does not recursively freeze nested objects.

## 5. Simplified deep freeze
```js
function deepFreeze(obj, seen = new WeakSet()) {
  if (obj === null || typeof obj !== 'object' || seen.has(obj)) return obj;
  seen.add(obj);
  for (const key of Reflect.ownKeys(obj)) {
    const descriptor = Object.getOwnPropertyDescriptor(obj, key);
    if ('value' in descriptor) deepFreeze(descriptor.value, seen);
  }
  return Object.freeze(obj);
}
```
This handles cycles and avoids invoking getters. It is intended for ordinary data objects and arrays, not arbitrary objects, functions, typed arrays or Map/Set internals.

## 6. React use case
Frozen configuration or development-time state checks can help detect accidental mutations. React state updates should create new references regardless of whether objects are frozen.

## Important Points to Remember
- Failed ordinary assignments may silently fail in sloppy mode and throw in strict mode.
- Object.defineProperty throws for prohibited changes.
- Existing accessor setters can still run on frozen objects.
- Object.freeze(new Map()) does not prevent map.set().
- A sealed writable data property can still become non-writable.

## Common Follow-up Questions
**Can we unfreeze an object?** No; create a new object.

**Is every frozen object sealed?** Yes, and every sealed object is non-extensible.

**Does freeze guarantee deep immutability?** No.
