# Node Architecture

## Overview

Node combines V8 (JavaScript execution), Node core APIs and libuv (event loop and asynchronous I/O support).

## Request flow

```text
Client → HTTP server → JavaScript handler
                         ↓
                  Database / OS / libuv
                         ↓
                  Completion callback → Response
```

While one request waits for I/O, the event loop can process other ready callbacks. Network I/O generally uses OS readiness mechanisms; operations such as asynchronous filesystem access and some crypto operations use libuv's thread pool.

```js
const fs = require('node:fs/promises');
async function readConfig() {
  const text = await fs.readFile('config.json', 'utf8');
  return JSON.parse(text);
}
```

Await suspends the async function, not the entire server. JSON parsing itself is synchronous.

## Important points

- Concurrency means handling overlapping work; parallelism means executing work simultaneously.
- A long synchronous loop blocks JavaScript callbacks, including HTTP handlers.
- Worker threads can help with CPU-intensive JavaScript; multiple processes can use multiple CPU cores.

## Interview questions

**Does every request get a thread?** No. Node can manage many connections through its event loop.

**Is every asynchronous operation handled by the thread pool?** No. Network sockets usually use OS asynchronous mechanisms.
