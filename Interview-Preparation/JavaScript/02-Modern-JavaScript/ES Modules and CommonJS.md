# ES Modules and CommonJS

## Overview
A module is a separate unit of code that can expose selected functionality to other files. Modules help us organize large applications, reuse code and avoid unnecessary global variables.

CommonJS (CJS) is the traditional module system used by Node.js. It uses `require()` and `module.exports`. ES Modules (ESM) are the standard JavaScript module system introduced in ES6. They use `import` and `export` and are supported by modern browsers and Node.js.

The main difference is that ESM has a statically analyzable module structure, while CommonJS loads modules through runtime function calls. This makes ESM especially useful for modern frontend tooling and tree shaking.

## 1. CommonJS

```js
// math.cjs
function add(a, b) {
  return a + b;
}
module.exports = { add };

// app.cjs
const { add } = require('./math.cjs');
console.log(add(2, 3)); // 5
```

### How does it work?
When Node.js requires a CommonJS module, it resolves the filename, checks its module cache, and, if necessary, loads and executes the module. The result is exposed through `module.exports`.

Node wraps CommonJS code in a function conceptually similar to:

```js
(function(exports, require, module, __filename, __dirname) {
  // Module code
});
```

This gives each module its own local scope. Requiring the same resolved module again normally returns the cached exports without executing the module again.

### exports vs module.exports

```js
exports.add = (a, b) => a + b; // Works

// In a separate module:
exports = { add: (a, b) => a + b }; // Does not replace module.exports
```

Initially, `exports` references the same object as `module.exports`. Reassigning the local `exports` variable does not change `module.exports`.

To export a single function:
```js
module.exports = function greet(name) {
  return `Hello ${name}`;
};
```

### Runtime loading
```js
if (process.env.NODE_ENV === 'development') {
  const logger = require('./logger.cjs');
  logger.start();
}
```
CommonJS allows conditional require calls. This flexibility can make static dependency analysis harder.

## 2. ES Modules

### Named exports
```js
// math.js
export function add(a, b) {
  return a + b;
}
export const PI = 3.14159;

// app.js
import { add, PI } from './math.js';
import { add as sum } from './math.js';
```

### Default exports
```js
// Button.jsx
export default function Button() {
  return <button>Submit</button>;
}

// App.jsx
import SubmitButton from './Button.jsx';
```
A module can have multiple named exports but only one default export. A default import can use any valid local identifier.

### Re-exports and barrel files
```js
// components/index.js
export { default as Button } from './Button.jsx';
export { default as Modal } from './Modal.jsx';

// App.jsx
import { Button, Modal } from './components/index.js';
```
Barrel files provide a convenient public API. However, large barrels can introduce unwanted dependencies, circular imports or slower development builds. Tree shaking depends on the bundler and side effects.

## 3. How ESM works internally
Conceptually, the module system:
1. Loads and parses the module graph.
2. Links imports to their corresponding exports.
3. Evaluates modules in dependency order, subject to cycles and asynchronous evaluation.

Static imports are known before evaluation. They must appear at module top level. Dynamic `import()` is available when runtime loading is needed.

### Live bindings
```js
// counter.js
export let count = 0;
export function increment() {
  count++;
}

// app.js
import { count, increment } from './counter.js';
console.log(count); // 0
increment();
console.log(count); // 1
```
An ESM import is a read-only live binding to the exported variable. The exporter can update it, and the importer observes the change. The importer cannot reassign the imported binding.

Compare CommonJS:
```js
// counter.cjs
let count = 0;
module.exports = { count, increment() { count++; } };
```
Here `module.exports.count` is a number copied when the object was created. Incrementing the local variable does not update that property. CommonJS can still expose changing values through object mutations or getters; it does not have ESM's automatic live binding semantics.

## 4. ESM in browsers and Node.js
Browser:
```html
<script type="module" src="./app.js"></script>
```
Browser module scripts are deferred by default, use strict mode and require valid module URLs (or an import map for bare specifiers).

Node.js: use `.mjs`, or `.js` in a package with:
```json
{ "type": "module" }
```
Use `.cjs` for explicit CommonJS files. Node also has version-dependent detection and interoperability rules.

## 5. Comparison
| Feature | CommonJS | ES Modules |
|---|---|---|
| Syntax | require, module.exports | import, export |
| Standard | Node-origin module system | ECMAScript standard |
| Dependency declaration | Runtime calls | Static imports plus dynamic import |
| Loading | require is synchronous | Module graph can evaluate asynchronously |
| Export semantics | Exported value/object | Live bindings |
| Tree shaking | More difficult, sometimes possible | Generally easier |
| Top-level await | Not directly supported | Supported |
| Browser support | Requires tooling | Native support |
| Strict mode | Not automatic | Automatic |

## 6. Circular dependencies
A circular dependency occurs when A imports B and B imports A. CommonJS may expose partially initialized exports. ESM links bindings before evaluation, but accessing an uninitialized lexical binding can throw a ReferenceError.

Avoid cycles by extracting shared logic into a third module or restructuring dependencies.

## 7. Practical frontend use cases
- Separate components, hooks, utilities and API clients.
- Expose reusable design-system components through named exports.
- Load route-specific modules with dynamic import.
- Keep Node tooling compatible with its configured module format.

## Important Points to Remember
- Static imports are not simply ordinary synchronous function calls.
- ESM is not automatically faster than CommonJS.
- Modules are normally evaluated once per module identity within the relevant loader.
- Modern Node versions can require certain synchronous ESM graphs; older versions differ. Dynamic import is a common interoperability option.
- ESM importing CommonJS generally receives module.exports as the default export; named export detection has limitations.
- Top-level this is undefined in ESM.

## Common Follow-up Questions
**Why is ESM preferred in frontend applications?** Its standard syntax, static dependency graph, browser support and compatibility with optimization tools make it a good default.

**Can we use import inside an if block?** Static import declarations cannot appear there. Use `await import('./module.js')` instead.

**Does importing only one named export guarantee a smaller bundle?** No. Bundler configuration, module side effects and dependency structure determine the final output.

**What is the difference between a default and named export?** A default export is the module's single default binding; named exports are accessed by their exported names.

**Can we modify an imported object?** The imported binding cannot be reassigned, but the object's properties may be mutable.

**What happens if we import a module twice?** Normally its evaluation is cached by module identity; both imports refer to the same module instance.
