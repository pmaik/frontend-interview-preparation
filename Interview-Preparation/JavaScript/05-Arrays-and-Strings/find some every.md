# find some every

## Overview
find returns the first matching element, some checks whether at least one element matches, and every checks whether all elements match. They short-circuit as soon as the answer is known.

```js
const nums = [1, 2, 3, 4];
nums.find(n => n > 2); // 3
nums.findIndex(n => n > 2); // 2
nums.some(n => n > 3); // true
nums.every(n => n > 0); // true
```
| Method | No match / empty input |
|---|---|
| find | undefined |
| findIndex | -1 |
| some | false |
| every | true for empty input |

## Practical use cases
```js
const selected = users.find(u => u.id === selectedId);
const hasErrors = fields.some(f => f.error);
const canSubmit = fields.length > 0 && fields.every(f => f.valid);
```
findLast and findLastIndex search from the end in modern runtimes.

## Important Points to Remember
- find visits holes as undefined; some and every skip holes.
- All use truthiness, not strictly boolean callback results.
- Async predicates are not awaited.
- find returning undefined may mean either no match or a matching undefined value; use findIndex if distinction matters.

## Common Follow-up Questions
**find vs filter?** find stops at the first match; filter collects all matches.

**Why does every([]) return true?** There is no element that violates the condition (vacuous truth).
