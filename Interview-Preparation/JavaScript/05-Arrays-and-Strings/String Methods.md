# String Methods

## Overview
Strings are immutable sequences of UTF-16 code units. String methods search, extract, transform and split text without changing the original string.

| Method | Purpose |
|---|---|
| includes / startsWith / endsWith | Check text |
| indexOf / lastIndexOf | Find index |
| slice / substring | Extract text |
| trim / trimStart / trimEnd | Remove surrounding whitespace |
| replace / replaceAll | Replace matches |
| split | Convert to array |
| toLowerCase / toUpperCase | Change case |
| padStart / padEnd | Pad text |
| match / matchAll / search | Regex matching |

```js
const text = '  Hello World  ';
text.trim().toLowerCase(); // 'hello world'
'hello'.slice(-2); // 'lo'
'hello'.substring(3,1); // 'el'
'a-a'.replace('a','b'); // 'b-a'
'a-a'.replaceAll('a','b'); // 'b-b'
'1'.padStart(3,'0'); // '001'
```
## Practical examples
```js
const matches = users.filter(u => u.name.toLowerCase().includes(query.trim().toLowerCase()));
const words = input.trim().split(/\s+/);
```
## Important Points to Remember
- slice supports negative indices; substring clamps negatives to zero and swaps reversed bounds.
- replace with a string replaces the first match; replaceAll with a regex requires the global flag.
- length counts code units, not necessarily visible characters.
- Use Intl.Segmenter for grapheme-aware text operations where supported.

## Common Follow-up Questions
**Does trim remove internal spaces?** No.

**Why avoid substr?** It is a legacy method; prefer slice or substring.
