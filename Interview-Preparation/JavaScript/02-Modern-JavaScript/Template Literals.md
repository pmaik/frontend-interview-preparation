# Template Literals

## Overview
Template literals are strings written using backticks. They support interpolation, expressions and multiline strings.

## Syntax and Examples
```js
const name = 'Aman';
const message = `Hello ${name}`;
const total = `Total: ${100 * 2}`;
const multiline = `First line
Second line`;
```

### Tagged templates
A tag function receives string segments and interpolated values separately.
```js
function tag(strings, ...values) {
  return { strings: [...strings], values };
}
tag`Hello ${name}!`;
```

## Practical Use Cases
```js
const url = `/api/users/${encodeURIComponent(userId)}`;
const className = `button ${isActive ? 'active' : ''}`;
```
CSS-in-JS libraries such as styled-components also use tagged templates.

## Comparison
| Regular strings | Template literals |
|---|---|
| Single or double quotes | Backticks |
| Concatenation | Interpolation |
| Escaped newlines | Direct multiline syntax |

## Important Points to Remember
- Expressions are evaluated when the template is evaluated.
- Whitespace and newlines are preserved.
- Tagged templates can return any type.
- Template literals do not automatically escape HTML, SQL or URLs.

## Common Follow-up Questions
**Can expressions be used?** Yes, including function calls and ternaries.

**What is a tagged template?** A function that processes string segments and substitutions.

**Do template literals prevent XSS?** No. Security depends on how the result is used.
