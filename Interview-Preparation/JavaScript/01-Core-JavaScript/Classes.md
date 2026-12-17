# Classes in JavaScript

## 1. Overview

Classes provide a clearer and more familiar syntax for creating objects
and implementing inheritance in JavaScript.

JavaScript classes are built on top of the prototype system. Methods
defined in a class body are placed on the class's prototype and are
shared by its instances. A class is not a completely separate
inheritance model; it uses JavaScript's existing prototypal inheritance.

## 2. Basic Class Example

``` javascript
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    console.log(`Hello, ${this.name}`);
  }
}

const user1 = new User("Alex");

user1.greet(); // Hello, Alex
```

What happens:

1.  `class User` defines a class.
2.  The `constructor()` method runs when we create an instance using
    `new`.
3.  `this.name` stores the name on the new object.
4.  `greet()` is available through `User.prototype`.

## 3. Inheritance with `extends`

A class can inherit from another class using the `extends` keyword.

``` javascript
class Animal {
  constructor(name) {
    this.name = name;
  }

  eat() {
    console.log(`${this.name} is eating`);
  }
}

class Dog extends Animal {
  bark() {
    console.log(`${this.name} is barking`);
  }
}

const dog = new Dog("Bruno");

dog.eat();  // Bruno is eating
dog.bark(); // Bruno is barking
```

`Dog` inherits the methods of `Animal` through the prototype chain.

## 4. Using `super`

The `super` keyword is used to call the parent class constructor or
access parent class methods.

``` javascript
class Animal {
  constructor(name) {
    this.name = name;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);
    this.breed = breed;
  }
}

const dog = new Dog("Bruno", "Labrador");

console.log(dog.name);  // Bruno
console.log(dog.breed); // Labrador
```

In a derived class constructor, `super()` must be called before using
`this`.

## 5. Getters and Setters

Getters and setters allow us to define methods that are accessed like
properties.

``` javascript
class User {
  constructor(name) {
    this._name = name;
  }

  get name() {
    return this._name;
  }

  set name(value) {
    this._name = value;
  }
}

const user = new User("Alex");

console.log(user.name); // Alex

user.name = "Sam";
console.log(user.name); // Sam
```

## 6. Static Methods

Static methods belong to the class itself, not to its instances.

``` javascript
class MathHelper {
  static add(a, b) {
    return a + b;
  }
}

console.log(MathHelper.add(2, 3)); // 5
```

We call `add()` using the class name. We cannot call it directly on an
instance.

## 7. Private Fields

A class can define private fields using the `#` prefix. They can only be
accessed from within the class body.

``` javascript
class BankAccount {
  #balance = 0;

  deposit(amount) {
    this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}

const account = new BankAccount();

account.deposit(100);
console.log(account.getBalance()); // 100
// console.log(account.#balance);  // SyntaxError
```

## 8. Important Points to Remember

-   Classes provide syntax for working with JavaScript's prototype-based
    object model.
-   A constructor runs when an instance is created with `new`.
-   Instance methods are stored on the class prototype.
-   `extends` sets up inheritance between classes.
-   `super()` calls the parent constructor in a derived class.
-   Static methods belong to the class, not its instances.
-   Private fields use `#` and cannot be accessed directly from outside
    the class.
-   Class declarations are subject to a Temporal Dead Zone and cannot be
    used before their declaration is evaluated.

## 9. Common Follow-up Questions

1.  Are JavaScript classes just syntactic sugar?
2.  How does inheritance work internally with classes?
3.  What is the difference between static and instance methods?
4.  What is the purpose of `super()`?
5.  How do private fields work?
6.  Where are class methods stored?
