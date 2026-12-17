# Property Descriptors

## Overview
Property descriptors describe the behavior of an object's own properties. They control whether a property can be updated, enumerated, deleted or reconfigured. JavaScript has data descriptors and accessor descriptors.

## 1. Data descriptors
```js
const user = {};
Object.defineProperty(user, 'id', {
  value: 101, writable: false,
  enumerable: true, configurable: false
});
```
| Attribute | Meaning |
|---|---|
| value | Stored value |
| writable | Whether ordinary assignment can update it |
| enumerable | Whether included in common enumeration |
| configurable | Whether deletion and most descriptor changes are allowed |

## 2. Default flags
```js
const obj = {};
Object.defineProperty(obj, 'x', { value: 1 });
Object.getOwnPropertyDescriptor(obj, 'x');
// { value: 1, writable: false, enumerable: false, configurable: false }
```
For a new property, omitted boolean flags default to false. Ordinary object literal data properties normally have all three flags true. When redefining existing properties, omitted fields generally preserve their current settings.

## 3. Accessor descriptors
```js
Object.defineProperty(user, 'label', {
  get() { return `User ${this.id}`; },
  enumerable: true, configurable: true
});
```
Accessor descriptors use get and set instead of value and writable. Mixing the two descriptor types is invalid.

## 4. Enumerability example
```js
const obj = { visible: 1 };
Object.defineProperty(obj, 'hidden', { value: 2 });
Object.keys(obj); // ['visible']
Reflect.ownKeys(obj); // ['visible', 'hidden']
```
Non-enumerable properties are not private: obj.hidden still works.

## 5. Configurability rules
A non-configurable property cannot be deleted or changed between data and accessor types. Its enumerability cannot change. A writable non-configurable data property may still change value or become non-writable; the reverse is prohibited.

## 6. Copying descriptors
```js
const copy = Object.create(
  Object.getPrototypeOf(user),
  Object.getOwnPropertyDescriptors(user)
);
```
This preserves own descriptors and prototype, but remains shallow and does not recreate internal slots of special built-ins.

## Practical Use Cases
Library metadata, read-only configuration, accessor APIs and understanding Object.freeze and Object.seal.

## Important Points to Remember
- Object.getOwnPropertyDescriptor returns undefined for missing or inherited properties.
- Spread copies enumerable values, not descriptors.
- defineProperties defines multiple properties.
- Non-writable does not mean nested objects are immutable.

## Common Follow-up Questions
**Writable vs configurable?** Writable controls data value assignment; configurable controls deletion and descriptor changes.

**Can we hide a property from Object.keys?** Yes, set enumerable to false where allowed.

**Can a property have both value and get?** No.
