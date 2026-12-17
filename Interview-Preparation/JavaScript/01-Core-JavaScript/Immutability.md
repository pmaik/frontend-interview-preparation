# Immutability in JavaScript

## 1. Overview

Immutability means not changing an existing value or object directly.
Instead, when we need a different value, we create a new value with the
required changes.

JavaScript primitive values are immutable. Objects and arrays are
mutable by default, but we can follow immutable update patterns when
working with them.

Immutability is especially useful in React and state management because
creating new references makes changes easier to track.

## 2. Example: Mutating an Object

``` javascript
const user = {
  name: "Alex",
  age: 25
};

user.age = 26; // Mutates the existing object
```

The existing object is changed.

## 3. Example: Updating Without Mutation

``` javascript
const user = {
  name: "Alex",
  age: 25
};

const updatedUser = {
  ...user,
  age: 26
};

console.log(user.age);        // 25
console.log(updatedUser.age); // 26
```

Here, we create a new object instead of changing the original object.

For nested data, we must also copy each level that we want to update:

``` javascript
const user = {
  name: "Alex",
  address: {
    city: "Delhi"
  }
};

const updatedUser = {
  ...user,
  address: {
    ...user.address,
    city: "Mumbai"
  }
};
```

## 4. `Object.freeze()`

`Object.freeze()` prevents changes to an object's own properties. It
prevents adding, removing, or changing those properties.

``` javascript
const user = {
  name: "Alex"
};

Object.freeze(user);

user.name = "Sam"; // Fails silently in non-strict mode;
// throws a TypeError in strict mode

console.log(user.name); // Alex
```

Important: `Object.freeze()` is shallow. It does not automatically
freeze nested objects.

``` javascript
const user = {
  name: "Alex",
  address: {
    city: "Delhi"
  }
};

Object.freeze(user);

user.address.city = "Mumbai"; // Allowed

console.log(user.address.city); // Mumbai
```

To freeze nested objects, each nested object must also be frozen.

## 5. `Object.seal()`

`Object.seal()` prevents adding or removing properties, but existing
writable properties can still be changed.

``` javascript
const user = {
  name: "Alex"
};

Object.seal(user);

user.name = "Sam"; // Allowed
user.age = 25;     // Not allowed
delete user.name;  // Not allowed

console.log(user.name); // Sam
```

Like `Object.freeze()`, `Object.seal()` is shallow.

## 6. `Object.preventExtensions()`

`Object.preventExtensions()` prevents new properties from being added to
an object. Existing properties can still be changed or deleted if their
descriptors allow it.

``` javascript
const user = {
  name: "Alex"
};

Object.preventExtensions(user);

user.name = "Sam"; // Allowed
user.age = 25;     // Not allowed
delete user.name;  // Allowed

console.log(user.name); // undefined
```

## 7. Comparison

  ------------------------------------------------------------------------------------
  Method                                          Add properties        Delete properties                  Change existing
                                                                     writable
                                                                     properties
  ------------------------------ ----------------- ----------------- -----------------
  `Object.preventExtensions()`          No                                 Yes                                         Yes

  `Object.seal()`                                     No                                 No                                         Yes

  `Object.freeze()`                                 No                                No                                         No
  ------------------------------------------------------------------------------------

These methods affect the object itself, not nested objects
automatically.

## 8. Why Is Immutability Useful in React?

React commonly uses reference changes to determine whether state or
props have changed.

For example, directly mutating an object in state and setting the same
object reference again may not trigger the update you expect.

Instead, create a new object:

``` javascript
setUser(previousUser => ({
  ...previousUser,
  age: 26
}));
```

This creates a new object reference, making the state update easier for
React to detect.

## 9. Important Points to Remember

-   Immutability means avoiding direct changes to existing data.
-   Primitive values are immutable; objects and arrays are mutable by
    default.
-   Spread syntax can help create new objects and arrays, but it creates
    shallow copies.
-   `Object.freeze()` prevents changes to an object's own properties.
-   `Object.seal()` prevents adding and removing properties, but allows
    changes to existing writable properties.
-   `Object.preventExtensions()` only prevents adding new properties.
-   These three methods are shallow.
-   Immutability is useful for predictable state updates and change
    detection.

## 10. Common Follow-up Questions

1.  What is immutability?
2.  What is the difference between `Object.freeze()` and
    `Object.seal()`?
3.  What is the difference between `Object.seal()` and
    `Object.preventExtensions()`?
4.  Is `Object.freeze()` deep or shallow?
5.  Why is immutability important in React?
6.  Does the spread operator create a deep copy?
