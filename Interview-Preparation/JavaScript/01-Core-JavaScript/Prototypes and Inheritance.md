# Prototypes and Inheritance in JavaScript

## 1. Overview

JavaScript uses **prototypal inheritance**. Every ordinary object has an
internal link to another object called its prototype (or has `null` as
its prototype).

When we try to access a property on an object, JavaScript first checks
the object itself. If the property is not found, it looks at the
object's prototype, then the prototype's prototype, and continues until
it finds the property or reaches `null`. This lookup path is called the
**prototype chain**.

Prototypal inheritance allows objects to share properties and methods
through this chain.

## 2. Example of the Prototype Chain

``` javascript
const animal = {
  eat() {
    console.log("Eating");
  }
};

const dog = Object.create(animal);

dog.bark = function () {
  console.log("Barking");
};

dog.bark(); // Barking
dog.eat();  // Eating
```

Here:

-   `dog` has its own `bark` method.
-   `dog` does not have its own `eat` method.
-   JavaScript finds `eat` on `animal`, which is the prototype of `dog`.

## 3. How to Check an Object's Prototype

``` javascript
const parent = { role: "admin" };
const child = Object.create(parent);

console.log(Object.getPrototypeOf(child) === parent); // true
console.log(child.role); // admin
console.log(Object.hasOwn(child, "role")); // false
```

`Object.getPrototypeOf()` returns an object's prototype.
`Object.hasOwn()` checks whether a property belongs directly to the
object rather than being inherited.

## 4. Constructor Functions and the `prototype` Property

Regular functions can be used as constructors with `new`. Their
`prototype` property becomes the prototype of objects created by those
constructor calls.

``` javascript
function User(name) {
  this.name = name;
}

User.prototype.greet = function () {
  console.log(`Hello, ${this.name}`);
};

const user1 = new User("Alex");
const user2 = new User("Sam");

user1.greet(); // Hello, Alex
user2.greet(); // Hello, Sam
```

Both instances can use the shared `greet` method through their prototype
chain.

## 5. What Is `Object.create()`?

`Object.create()` creates a new object and sets the supplied object as
its prototype.

``` javascript
const person = {
  greet() {
    console.log("Hello");
  }
};

const employee = Object.create(person);

employee.name = "Alex";
employee.greet(); // Hello
```

## 6. Important Distinction: `prototype` vs `__proto__`

-   `prototype` is a property on certain functions, especially functions
    used as constructors. It is used as the prototype for instances
    created with `new`.
-   `__proto__` is a legacy accessor that exposes an object's internal
    prototype in many environments. Prefer `Object.getPrototypeOf()` and
    `Object.setPrototypeOf()` for explicit prototype operations.

An object does not normally have a `prototype` property just because it
is an object.

## 7. Important Points to Remember

-   JavaScript inheritance is based on objects linked through
    prototypes.
-   Property lookup follows the prototype chain.
-   The chain ends when the prototype is `null`.
-   Constructor functions share methods through their `.prototype`
    property.
-   `Object.create()` creates an object with a chosen prototype.
-   The prototype chain is different from the scope chain: the prototype
    chain is used for property lookup; the scope chain is used for
    variable lookup.

## 8. Common Follow-up Questions

1.  What is prototypal inheritance?
2.  What is the prototype chain?
3.  What is the difference between `prototype` and `__proto__`?
4.  What does `Object.create()` do?
5.  How does JavaScript find an inherited property?
6.  What is the difference between an own property and an inherited
    property?
