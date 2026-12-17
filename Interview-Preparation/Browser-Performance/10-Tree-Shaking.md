# Tree Shaking

## Overview
Tree shaking is a build-time optimization that removes unused exports and related code when the bundler can prove that removing them is safe. ES modules help because their import and export structure is statically analyzable.

## 1. Example
```js
// math.js
export const add = (a, b) => a + b;
export const multiply = (a, b) => a * b;
// app.js
import { add } from './math.js';
console.log(add(2, 3));
```
A production bundler can remove multiply if it is unused and its initialization has no observable side effects.

## 2. Internal working
The bundler builds a module graph, marks used exports and determines which modules or statements must execute. Dead-code elimination and minification then remove safe unused code. The exact steps vary by bundler.

## 3. Side effects
```js
// register.js
window.addEventListener('resize', handler);
```
Even if no exports are used, importing this module can change application behavior. CSS imports and polyfill registration are also common side effects.

Webpack package metadata can describe side-effectful files:
```json
{ "sideEffects": ["**/*.css", "./src/register.js"] }
```
Do not blindly set sideEffects to false: required initialization or styles may disappear. The field is a promise about module evaluation, not a claim that every exported function is pure.

## 4. ES modules vs CommonJS
ES modules expose static import/export relationships. CommonJS uses runtime require and module.exports, which can make analysis harder. Some bundlers optimize common CommonJS patterns, so it is not an absolute limitation.

## 5. Common mistakes
- Transpiling ES modules to CommonJS before bundling unnecessarily.
- Assuming barrel files always prevent tree shaking; they can work when exports and side effects are analyzable.
- Assuming namespace imports always include everything; static property access may be optimized.
- Testing only development builds.

## Comparison
| Technique | Purpose |
|---|---|
| Tree shaking | Remove unused code |
| Minification | Reduce representation size and eliminate some dead code |
| Dynamic import | Load a module asynchronously, often in a separate chunk |

## Common Follow-up Questions
**Does tree shaking work at runtime?** No, it is primarily a build-time optimization.

**Can unused functions with side effects be removed?** Their declarations may be removable, but observable side effects during module evaluation must be preserved.

**How do you verify it?** Inspect production bundle output and compare analyzer reports.
