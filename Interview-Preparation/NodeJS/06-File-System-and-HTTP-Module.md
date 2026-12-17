# File System and HTTP Module

## Overview

Node includes built-in modules for filesystem operations and HTTP servers. Express builds on the HTTP capabilities.

```js
const fs = require('node:fs/promises');
async function main() {
  await fs.writeFile('note.txt', 'Hello');
  console.log(await fs.readFile('note.txt', 'utf8'));
}
main().catch(console.error);
```

Avoid synchronous filesystem calls in frequently used request handlers because they block the event loop.

```js
const http = require('node:http');
http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/health') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    return res.end(JSON.stringify({ ok: true }));
  }
  res.writeHead(404);
  res.end('Not found');
}).listen(3000);
```

Run with `node server.js`, then visit `http://localhost:3000/health`.

## Interview questions

**Why Express instead of raw HTTP?** Express simplifies routing, middleware and request/response handling.

**Why use async filesystem APIs?** They allow other callbacks to execute while I/O is pending.

**Security concern?** Never directly use untrusted input as a filesystem path; restrict access to permitted files.
