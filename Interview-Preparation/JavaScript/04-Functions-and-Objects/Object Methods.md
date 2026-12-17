# Object Methods

## Overview
Object methods are functions stored as object properties. JavaScript also provides static Object methods for creating, inspecting and transforming objects. Understanding ownership, enumerability and references is important for frontend data handling.

## 1. Instance methods and this
```js
const user = { name: 'Aman', greet() { return `Hi ${this.name}`; } };
user.greet(); // Hi Aman
const greet = user.greet.bind(user);
greet(); // Hi Aman
```
Detaching a method without binding can lose its receiver.

## 2. Common static methods
| Method | Purpose |
|---|---|
| Object.keys | Own enumerable string keys |
| Object.values | Corresponding values |
| Object.entries | Corresponding key-value pairs |
| Object.fromEntries | Create object from entries |
| Object.assign | Copy own enumerable properties into target |
| Object.hasOwn | Check own property |
| Object.create | Create with specified prototype |
| Object.getOwnPropertyNames | All own string keys |
| Object.getOwnPropertySymbols | All own symbol keys |
| Reflect.ownKeys | All own string and symbol keys |

## 3. Ownership and enumeration
```js
const obj = Object.create({ inherited: 1 });
obj.own = 2;
Object.defineProperty(obj, 'hidden', { value: 3 });
Object.keys(obj); // ['own']
Object.hasOwn(obj, 'inherited'); // false
'inherited' in obj; // true
Reflect.ownKeys(obj); // ['own', 'hidden']
```
for...in includes inherited enumerable string properties. Object.keys does not.

## 4. Copying and merging
```js
const original = { address: { city: 'Delhi' } };
const copy = Object.assign({}, original);
copy.address.city = 'Mumbai';
console.log(original.address.city); // Mumbai
```
Object.assign and spread are shallow. assign mutates the target and can invoke target setters; spread creates own data properties. Both read enumerable source getters.

## 5. Transforming objects
```js
const prices = { apple: 10, banana: 20 };
const doubled = Object.fromEntries(
  Object.entries(prices).map(([key, value]) => [key, value * 2])
);
```
Useful for form values, filters and API payloads.

## 6. Object.create
```js
const dictionary = Object.create(null);
dictionary.name = 'Aman';
Object.hasOwn(dictionary, 'name'); // true
```
A null-prototype object does not inherit Object.prototype methods. Object.create can also accept property descriptors as its second argument.

## Important Points to Remember
- Object.keys excludes symbols and non-enumerable properties.
- Integer-index keys are ordered before other string keys in ordinary object enumeration.
- Object.hasOwn works even when hasOwnProperty is shadowed or absent.
- Object.fromEntries can create symbol-keyed properties, but Object.entries omits them.

## Common Follow-up Questions
**Object.assign vs spread?** Both copy shallowly, but assign writes to an existing target while spread creates properties on a new object literal.

**How check an inherited property?** Use in; use Object.hasOwn for own properties only.

**How deep-copy supported data?** structuredClone handles many built-in types and cycles, but not functions or arbitrary prototype/descriptor preservation.
