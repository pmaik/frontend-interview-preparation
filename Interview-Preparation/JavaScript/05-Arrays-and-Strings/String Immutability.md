# String Immutability

## Overview
Strings are primitive and immutable. Once a string value is created, its characters cannot be changed. Operations produce new string values, while variables can be reassigned.

```js
let name = 'Aman';
name[0] = 'R'; // ignored in sloppy mode; throws in strict mode
name = 'R' + name.slice(1); // 'Rman'
const original = 'hello';
const upper = original.toUpperCase(); // 'HELLO'
```
## UTF-16 and Unicode
```js
'😀'.length; // 2
[...'😀'].length; // 1 code point
```
A visible character may contain multiple code points, such as a family emoji. Intl.Segmenter can identify grapheme clusters.

## Practical use case
For repeated character changes, use an array and join it back into a string, considering Unicode requirements.
```js
const chars = [...'hello'];
chars[0] = 'H';
chars.join(''); // 'Hello'
```
## Important Points to Remember
- const prevents reassignment; immutability is a property of the string value itself.
- String methods do not mutate strings.
- Engines may optimize string storage and concatenation; do not assume each operation always copies all characters.

## Common Follow-up Questions
**Are arrays immutable?** No, their elements can be changed.

**Is new String('x') the same as 'x'?** No, the former is a wrapper object; prefer primitive strings.
