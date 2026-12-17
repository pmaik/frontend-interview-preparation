# Nullish Coalescing

## Overview
The nullish coalescing operator (`??`) returns the right-hand value only when the left-hand value is null or undefined. It preserves valid falsy values.

## Syntax and Examples
```js
null ?? 'default'; // 'default'
undefined ?? 10; // 10
0 ?? 10; // 0
false ?? true; // false
'' ?? 'Guest'; // ''
```

## Comparison
| Input | `value ?? 'default'` | `value || 'default'` |
|---|---|---|
| null | default | default |
| undefined | default | default |
| 0 | 0 | default |
| false | false | default |
| empty string | empty string | default |
| NaN | NaN | default |

## Practical Use Cases
```js
const count = response?.data?.count ?? 0;
const pageSize = settings.pageSize ?? 20;
const enabled = settings.enabled ?? true;
```
A dashboard count of zero is valid data and should not be replaced by a nonzero fallback.

## Important Points to Remember
- Right-hand expression runs only if the left side is nullish.
- Mixing ?? directly with && or || requires parentheses.
- `??=` assigns only if the current value is nullish.
- Destructuring and parameter defaults handle only undefined.

## Common Follow-up Questions
**When use ?? instead of ||?** When falsy values are valid.

**Does ?? handle NaN?** No. Use Number.isNaN to detect NaN.

**What is nullish assignment?** `settings.limit ??= 10` assigns only when limit is null or undefined.
