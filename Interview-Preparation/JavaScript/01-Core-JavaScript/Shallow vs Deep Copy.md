# Shallow Copy vs Deep Copy in JavaScript

## 1. Overview

A copy creates another value based on an existing value.

A **shallow copy** creates a new outer object, but nested objects are
still shared with the original object.

A **deep copy** creates a copy of the object and its nested data, so
changes to copied nested objects do not affect the original.

This difference matters when working with objects and arrays that
contain other objects or arrays.

## 2. Shallow Copy

Common ways to create shallow copies include:

-   Spread syntax (`...`)
-   `Object.assign()`
-   Array methods such as `slice()` for arrays

Example:

``` javascript
const original = {
  name: "Alex",
  address: {
    city: "Delhi"
  }
};

const copy = { ...original };

copy.name = "Sam";
copy.address.city = "Mumbai";

console.log(original.name);         // Alex
console.log(original.address.city); // Mumbai
```

Why?

-   `copy` is a new outer object.
-   The nested `address` object is shared by `original` and `copy`.
-   Changing a top-level property on `copy` does not change `original`.
-   Changing the shared nested object affects what both references see.

## 3. Deep Copy

A deep copy duplicates nested objects as well.

For supported data, `structuredClone()` is a convenient built-in option
in modern JavaScript environments.

``` javascript
const original = {
  name: "Alex",
  address: {
    city: "Delhi"
  }
};

const copy = structuredClone(original);

copy.address.city = "Mumbai";

console.log(original.address.city); // Delhi
console.log(copy.address.city);    // Mumbai
```

The nested `address` object is copied, so the two objects do not share
that nested object.

## 4. `JSON.parse(JSON.stringify())`

Another commonly seen technique is:

``` javascript
const copy = JSON.parse(JSON.stringify(original));
```

However, it has important limitations:

-   `undefined`, functions, and symbols are not preserved as normal
    object values.
-   `Date` values become strings.
-   `Map` and `Set` do not retain their original types.
-   `BigInt` causes an error during JSON stringification.
-   Circular references cause an error.

Use this only when the data is known to be simple JSON-compatible data.

## 5. `structuredClone()` Limitations

`structuredClone()` supports many built-in data types and circular
references, but it does not clone every possible JavaScript value.

For example, functions and DOM nodes cannot be cloned with it, and
custom prototype chains and property descriptors are not preserved as a
general-purpose clone of an arbitrary object.

## 6. Comparison

  Feature                                  Shallow Copy     Deep Copy
  ---------------------------------------- ---------------- ---------------------------
  Creates a new outer object               Yes              Yes
  Copies nested objects independently      No               Yes, for supported values
  Nested references shared with original   Yes              No, for cloned data
  Performance                              Usually faster   Usually more work
  Example                                  `{ ...obj }`     `structuredClone(obj)`

## 7. Important Points to Remember

-   Spread syntax and `Object.assign()` make shallow copies, not deep
    copies.
-   A shallow copy duplicates only the first level.
-   Nested objects remain shared in a shallow copy.
-   `structuredClone()` is useful for deep-copying supported data.
-   `JSON.parse(JSON.stringify())` has several data-type limitations.
-   Always choose a copying method based on the data you need to
    support.

## 8. Common Follow-up Questions

1.  Is `Object.assign()` a shallow or deep copy?
2.  Is the spread operator a shallow or deep copy?
3.  How can you create a deep copy in JavaScript?
4.  What are the limitations of JSON-based cloning?
5.  What types does `structuredClone()` support?
