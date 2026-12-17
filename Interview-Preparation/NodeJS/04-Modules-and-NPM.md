# Modules and NPM

## Overview

Modules split code into reusable files. Node supports CommonJS and ES modules.

```js
// math.cjs
module.exports = { add: (a, b) => a + b };
// app.cjs
const { add } = require('./math.cjs');
```

```js
// math.mjs
export const add = (a, b) => a + b;
// app.mjs
import { add } from './math.mjs';
```

Use `.mjs` or `"type": "module"` in package.json for explicit ES module configuration. `.cjs` explicitly selects CommonJS.

## NPM essentials

```bash
npm init -y
npm install express
npm install -D nodemon
npm ci
```

`package.json` describes dependencies and scripts. `package-lock.json` records resolved versions; commit it for reproducible installs. `npm ci` installs from the lockfile and fails if it conflicts with package.json.

## Interview questions

**dependencies vs devDependencies?** Runtime packages versus development/build/test tooling.

**What is semantic versioning?** MAJOR.MINOR.PATCH; major indicates breaking changes under semver conventions.

**require vs import?** CommonJS uses require and module.exports; ESM uses import/export and supports static analysis and top-level await.
