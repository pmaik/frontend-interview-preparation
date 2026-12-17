# Symbols

## Overview
A Symbol is a primitive type introduced in ES6. Every call to Symbol() creates a unique value, even with the same description. Symbols help avoid property-key collisions and implement JavaScript protocols.

## Syntax and Examples
```js
const a = Symbol('id');
const b = Symbol('id');
a === b; // false
const id = Symbol('id');
const user = { name: 'Aman', [id]: 101 };
user[id]; // 101
```

### Global symbol registry
```js
Symbol.for('app.id') === Symbol.for('app.id'); // true
Symbol.keyFor(Symbol.for('app.id')); // 'app.id'
```

### Well-known symbols
```js
const collection = {
  *[Symbol.iterator]() {
    yield 1;
    yield 2;
  }
};
console.log([...collection]); // [1, 2]
```

## Practical Use Cases
Collision-resistant library metadata, custom iterables and custom object string tags using Symbol.toStringTag.

## Important Points to Remember
- Symbols are immutable primitives.
- Symbol() cannot be called with new.
- Descriptions are labels, not identifiers.
- Object.keys and JSON.stringify omit symbol-keyed properties.
- Reflect.ownKeys and Object.getOwnPropertySymbols can discover them.
- Object spread copies enumerable symbol properties.
- Symbols do not provide true privacy.

## Common Follow-up Questions
**Symbol.for vs Symbol()?** Symbol.for reuses a registered symbol for a key; Symbol() creates a new one.

**Are symbol properties private?** No.

**Can symbols be converted to strings?** Explicitly with String(symbol), yes; implicit concatenation generally throws.
