# CSS Specificity

## Overview
Specificity is the weight of a CSS selector used to resolve competing declarations after higher-priority cascade rules have been considered. It is not the entire cascade: origin, importance, cascade layers and other factors can take precedence over selector specificity.

## 1. Specificity calculation
Use a tuple (ID, class, type), compared from left to right.
| Selector | Specificity |
|---|---|
| * | (0,0,0) |
| button | (0,0,1) |
| .primary | (0,1,0) |
| button:hover | (0,1,1) |
| [disabled] | (0,1,0) |
| #app .primary | (1,1,0) |
| div::before | (0,0,2) |

Combinators do not add weight. One ID outweighs any number of classes within the same cascade context. Inline styles have a separate precedence above normal author stylesheet rules.

## 2. Cascade order
For applicable declarations, the browser considers origin and importance (including layers), then specificity, scoping proximity when relevant, then source order. Normal author rules outrank normal user and user-agent rules; important origin precedence reverses. Active transitions have special high precedence; animations outrank normal declarations but not important ones.
```css
#app .title { color: red; }
.title { color: blue; }
```
Red wins if both rules are in the same origin/layer and have equal importance. With equal specificity, the later declaration wins (assuming equal scoping proximity).

## 3. Modern pseudo-classes
```css
:is(#app, .panel) button { color: red; } /* (1,0,1) */
:where(#app, .panel) button { color: blue; } /* (0,0,1) */
.card:not(.disabled) { opacity: 1; } /* (0,2,0) */
.card:has(> img) { padding: 0; } /* (0,1,1) */
```
:is(), :not() and :has() take the highest specificity of their argument selector list, not necessarily the matching branch. :where() always contributes zero. Pseudo-elements count like type selectors; ordinary pseudo-classes count like classes.

## 4. Cascade layers
```css
@layer reset, components, utilities;
@layer components { #app .button { color: red; } }
@layer utilities { .button { color: blue; } }
```
Blue wins for normal declarations because utilities is a later layer. Unlayered normal author rules outrank layered normal rules. For important declarations, layer priority reverses. Layers help control overrides without increasing specificity.

## 5. Inheritance vs specificity
```css
#parent { color: red; }
span { color: blue; }
```
A span inside the parent is blue because its own declaration wins over an inherited value. Inheritance is not a specificity contest between parent and child selectors. Color and font properties commonly inherit; margin and padding generally do not.

## 6. Practical debugging
When a style is not applied, inspect the element in DevTools. Check whether the selector matches, the declaration is valid, media conditions are active, and another rule overrides it. Inspect computed styles and cascade layers before adding !important.
In component libraries, prefer supported theme overrides, component slots and predictable layer order. CSS Modules scope class names but do not automatically increase specificity.

## Important Points to Remember
- !important changes cascade importance, not selector specificity.
- Inline normal styles can be overridden by applicable important author declarations.
- Avoid deeply nested selectors and unnecessary IDs.
- Prefer :where() for easily overridden defaults.

## Common Follow-up Questions
**Which wins: .a.b or #id?** #id, when cascade priority is equal.

**Can source order beat specificity?** Only when higher cascade criteria, including specificity, are tied.

**What is the difference between :is and :where?** Both match alternatives, but :where has zero specificity.

**Why does a low-specificity rule sometimes win?** It may have higher importance, origin or layer priority.
