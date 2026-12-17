# this Output Questions

## Overview
Assume strict mode for ordinary standalone functions. Arrow functions capture lexical this.

Predict the output before reading each answer. Treat snippets as independent.

## 1. Predict the output
```js
"use strict";
const obj={x:10, get(){return this.x;}};
console.log(obj.get());
```

**Answer and explanation:** 10. The receiver is obj.

## 2. Predict the output
```js
"use strict";
const obj={x:10, get(){return this.x;}};
const get=obj.get; console.log(get());
```

**Answer and explanation:** TypeError. Standalone strict call has undefined this.

## 3. Predict the output
```js
const obj={x:10,get(){return ()=>this.x;}};
const fn=obj.get(); console.log(fn.call({x:20}));
```

**Answer and explanation:** 10. call cannot replace an arrow’s lexical this.

## 4. Predict the output
```js
function f(){return this.x;}
const g=f.bind({x:1});
console.log(g.call({x:2}));
```

**Answer and explanation:** 1. The bound receiver wins for ordinary calls.

## 5. Predict the output
```js
const a={x:1, f(){return this.x;}};
const b={x:2,f:a.f}; console.log(b.f());
```

**Answer and explanation:** 2. Ordinary method this depends on the call site.

## 6. Predict the output
```js
function User(name){this.name=name;}
const Bound=User.bind({name:"old"},"new");
console.log(new Bound().name);
```

**Answer and explanation:** new. Constructor invocation uses the new instance rather than the bound receiver.
