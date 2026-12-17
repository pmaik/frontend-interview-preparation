# Node Basics

## Overview

Node.js is a JavaScript runtime built on the V8 engine. It lets JavaScript run outside the browser, for example to build APIs, command-line tools and servers.

## How it differs from browser JavaScript

| Browser | Node.js |
|---|---|
| DOM and window | process and filesystem APIs |
| User interface | Server-side logic |
| Browser security sandbox | OS access according to process permissions |

Node is particularly useful for I/O-heavy applications such as APIs that spend time waiting for databases or networks. CPU-heavy synchronous work can block other requests.

```js
console.log(process.version);
console.log(process.env.NODE_ENV);
```

## Interview questions

**Is Node.js a language or framework?** Neither. It is a runtime for JavaScript.

**Is Node.js single-threaded?** JavaScript normally executes on one thread per isolate, but Node uses OS facilities, a thread pool and optional worker threads.

**Why use Node for full stack?** Teams can use JavaScript or TypeScript on both frontend and backend, although the runtime APIs and security responsibilities differ.
