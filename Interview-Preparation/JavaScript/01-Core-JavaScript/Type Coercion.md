# Type Coercion in JavaScript

## 1. Overview

Type coercion is the process of converting a value from one data type to
another.

JavaScript performs two kinds of conversion:

-   **Implicit coercion:** JavaScript converts a value automatically
    when an operation requires it.
-   **Explicit conversion:** The developer converts a value
    intentionally using functions such as `Number()`, `String()`, and
    `Boolean()`.

Understanding type coercion helps explain why some JavaScript
expressions produce unexpected results.

## 2. Implicit Type Coercion

JavaScript may automatically convert values during operations.

### Example 1: String Concatenation

``` javascript
console.log("5" + 2); // "52"
```

The `+` operator performs string concatenation when a string is
involved, so the number `2` is converted to a string.

### Example 2: Numeric Subtraction

``` javascript
console.log("5" - 2); // 3
```

The `-` operator expects numeric values, so JavaScript converts the
string `"5"` to the number `5`.

### Example 3: Equality

``` javascript
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

The loose equality operator `==` may convert types before comparing
values. The strict equality operator `===` does not perform this kind of
type conversion.

## 3. Explicit Type Conversion

We can convert values ourselves.

``` javascript
console.log(Number("123"));  // 123
console.log(String(123));    // "123"
console.log(Boolean(1));     // true
console.log(parseInt("42px", 10)); // 42
```

Prefer explicit conversion when it makes the intended behaviour clearer.

## 4. Truthy and Falsy Values

JavaScript converts values to booleans in conditions.

The main falsy values are:

-   `false`
-   `0` and `-0`
-   `0n`
-   `""` (empty string)
-   `null`
-   `undefined`
-   `NaN`

All other values are truthy, including empty arrays `[]` and empty
objects `{}`.

``` javascript
if ("hello") {
  console.log("This runs");
}

if ([]) {
  console.log("An empty array is also truthy");
}
```

## 5. What Is `NaN`?

`NaN` means **Not-a-Number**. It is a special numeric value that
represents an invalid or undefined numeric result.

``` javascript
console.log(Number("hello")); // NaN

console.log(typeof NaN);      // "number"
console.log(Number.isNaN(NaN)); // true
```

A notable behaviour is that `NaN` is not equal to itself:

``` javascript
console.log(NaN === NaN); // false
```

Use `Number.isNaN()` when you specifically need to check whether a value
is `NaN`.

## 6. `typeof` and `instanceof`

### `typeof`

`typeof` returns a string describing the type of a value.

``` javascript
typeof "hello";    // "string"
typeof 10;         // "number"
typeof undefined;  // "undefined"
typeof true;       // "boolean"
typeof function() {}; // "function"
typeof null;       // "object" (historical JavaScript behaviour)
```

### `instanceof`

`instanceof` checks whether a constructor's prototype appears in an
object's prototype chain.

``` javascript
const numbers = [];

console.log(numbers instanceof Array);  // true
console.log(numbers instanceof Object); // true
```

`instanceof` is mainly useful for checking object relationships. It is
not a general replacement for `typeof`.

## 7. Important Points to Remember

-   Type coercion means converting a value from one type to another.
-   Implicit coercion happens automatically; explicit conversion is
    requested by the developer.
-   `==` allows certain type conversions; `===` compares without that
    coercion.
-   Empty arrays and empty objects are truthy.
-   `typeof null` returns `"object"` because of a historical language
    behaviour.
-   `typeof NaN` returns `"number"`.
-   Use `Number.isNaN()` to check for `NaN`.

## 8. Common Follow-up Questions

1.  What is the difference between implicit and explicit coercion?
2.  What is the difference between `==` and `===`?
3.  What are the falsy values in JavaScript?
4.  Why is `typeof null` equal to `"object"`?
5.  What is `NaN`, and how do you check for it?
6.  What is the difference between `typeof` and `instanceof`?
