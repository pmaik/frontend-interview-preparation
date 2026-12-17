# Pass by Value vs Reference in JavaScript

## 1. Overview

JavaScript passes function arguments **by value**. This means the
function receives a copy of the value stored in the variable.

For primitive values, the copied value is the primitive itself. For
objects, the copied value is a reference to the same object. This is why
a function can change an object's properties through its parameter, but
reassigning the parameter does not change the original variable.

A useful way to say this in an interview is: 
**JavaScript is pass-by-value; for objects, the value being copied is an object
reference.**

## 2. Primitive Values

Primitive values include strings, numbers, booleans, `null`,
`undefined`, symbols, and bigints.

When a primitive is passed to a function, the function receives its own
copy of that value.

``` javascript
let age = 25;

function updateAge(value) {
  value = 30;
}

updateAge(age);

console.log(age); // 25
```

Changing the parameter does not change the original `age` variable.

## 3. Objects

When an object is passed to a function, the parameter receives a copy of
the reference to that object. Both references point to the same object.

``` javascript
const user = {
  name: "Alex"
};

function updateUser(value) {
  value.name = "Sam";
}

updateUser(user);

console.log(user.name); // Sam
```

The function changes the same object, so the change is visible through
`user`.

## 4. Reassigning an Object Parameter

Reassigning the parameter does not replace the original variable's
object.

``` javascript
const user = {
  name: "Alex"
};

function replaceUser(value) {
  value = {
    name: "Sam"
  };
}

replaceUser(user);

console.log(user.name); // Alex
```

The parameter `value` is reassigned to a different object reference. The
original `user` variable still refers to the first object.

## 5. Quick Comparison

  -----------------------------------------------------------------------
  Operation inside the function                             Effect on original value
  ----------------------------------- -----------------------------------
  Reassign a primitive parameter                          No change

  Change a property through an object                Original object changes
  parameter                           

  Reassign an object parameter                             Original variable still refers to
                                        its original object
  -----------------------------------------------------------------------

## 6. Important Points to Remember

-   JavaScript uses pass-by-value for function arguments.
-   For an object argument, the copied value is a reference to the
    object.
-   Mutating the object through that reference can be seen outside the
    function.
-   Reassigning the parameter does not reassign the caller's variable.
-   Avoid saying simply that JavaScript passes objects "by reference";
    that wording can be misleading in interviews.

## 7. Common Follow-up Questions

1.  Is JavaScript pass-by-value or pass-by-reference?
2.  Why can a function modify an object's properties?
3.  What happens if we reassign an object parameter?
4.  What is the difference between mutation and reassignment?
5.  Are arrays also passed using the same rules?
