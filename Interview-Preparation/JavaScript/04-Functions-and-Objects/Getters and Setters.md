# Getters and Setters

## Overview
Getters and setters are accessor functions invoked when a property is read or assigned. They provide property-style access to computed values or controlled updates without requiring explicit method calls.

## 1. Syntax
```js
const user = {
  firstName: 'Aman', lastName: 'Sharma',
  get fullName() { return `${this.firstName} ${this.lastName}`; },
  set fullName(value) {
    [this.firstName, this.lastName] = value.split(' ');
  }
};
user.fullName; // Aman Sharma
user.fullName = 'Ravi Kumar';
```
The getter runs on read; the setter runs on assignment. This simple setter assumes a two-part name.

## 2. Validation with private fields
```js
class Product {
  #price = 0;
  get price() { return this.#price; }
  set price(value) {
    if (!Number.isFinite(value) || value < 0) throw new Error('Invalid price');
    this.#price = value;
  }
}
const product = new Product();
product.price = 100;
```
The setter validates updates while the private field stores the actual value.

## 3. Common mistake: recursion
```js
const obj = {
  set name(value) { this.name = value; }
};
// obj.name = 'Aman'; // recursive setter, RangeError
```
Use a separate backing property or private field instead.

## 4. Getter vs method
| Getter | Method |
|---|---|
| user.fullName | user.getFullName() |
| No parameters | Can accept parameters |
| Suitable for derived properties | Suitable for explicit operations |

## Important Points to Remember
- Getters take zero parameters; setters take exactly one.
- Getters are not automatically cached.
- Object spread reads enumerable getters and copies their results.
- Avoid expensive work and unexpected side effects in getters.
- A getter-only property cannot be assigned through ordinary assignment.

## Common Follow-up Questions
**Can a frozen object still execute a setter?** Yes, freezing does not remove accessor functions.

**Are class getters own properties?** Ordinary class accessors are defined on the prototype; object literal accessors are own properties.

**Does a setter return the assigned value?** The assignment expression evaluates to the right-hand value; the setter's return value is ignored.
