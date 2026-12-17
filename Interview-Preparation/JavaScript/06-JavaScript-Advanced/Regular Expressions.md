# Regular Expressions

## Overview
Regular expressions (regex) describe text patterns for matching, searching, replacing and basic validation. JavaScript supports regex literals and the RegExp constructor.

## 1. Syntax and flags
```js
const pattern = /hello/i;
pattern.test('HELLO'); // true
const dynamic = new RegExp('hello', 'i');
```
| Pattern | Meaning |
|---|---|
| ^ / $ | Start / end anchors |
| \d / \w / \s | Digit / word character / whitespace |
| [a-z] | Character range |
| * / + / ? | Zero or more / one or more / optional |
| {2,4} | Two to four repetitions |
| (abc) / (?:abc) | Capturing / noncapturing group |
| a|b | Alternation |
Flags: g global, i case-insensitive, m multiline anchors, s dotAll, u Unicode-aware, y sticky.

## 2. Common methods
```js
/^\d{6}$/.test('123456'); // true
'abc123'.match(/\d+/); // ['123', ...match metadata]
'a1 b2'.replace(/\d/g, '#'); // 'a# b#'
'one  two'.split(/\s+/); // ['one','two']
```
## 3. Groups and greediness
```js
const match = /(?<year>\d{4})-(?<month>\d{2})/.exec('2026-12');
match.groups.year; // '2026'
'<b>A</b><b>B</b>'.match(/<b>.*?<\/b>/g); // two matches
```
Greedy quantifiers consume as much as possible; lazy quantifiers consume as little as needed. This example is not a general HTML parser.

## 4. Stateful regex
```js
const re = /a/g;
re.test('a'); // true
re.test('a'); // false (lastIndex changed)
```
Global and sticky regexes update lastIndex when used with test/exec. Avoid reusing them for independent validation unless resetting state.

## Important Points to Remember
- Escape user input before inserting it as literal regex text (RegExp.escape where supported).
- Avoid complex nested quantifiers on untrusted input; catastrophic backtracking can block the main thread.
- Regex validates patterns, not necessarily semantic correctness (e.g. calendar dates or email deliverability).
- JavaScript \w is not a general Unicode letter matcher; use Unicode property escapes where appropriate.

## Common Follow-up Questions
**test vs exec?** test returns a boolean; exec returns match details or null.

**match vs matchAll?** matchAll returns an iterator with match details and groups for global matching.

**Why does a global regex sometimes alternate true/false?** Its lastIndex changes across calls.
