# Middleware

## Overview

Middleware is a function that runs during the request-response lifecycle. It can inspect requests, modify them, terminate the response or pass control to the next handler.

```js
const express = require('express');
const app = express();
app.use((req, res, next) => {
  console.log(req.method, req.path);
  next();
});
app.use(express.json());
app.get('/health', (req, res) => res.json({ ok: true }));
app.use((req, res) => res.status(404).json({ error: 'Not found' }));
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  console.error(err);
  res.status(500).json({ error: 'Internal error' });
});
app.listen(3000);
```

## Common uses

Authentication, logging, parsing, rate limiting, CORS and error handling. Order matters: parsing must run before handlers that need the parsed body, and error middleware normally comes after routes.

## Interview questions

**What happens without next()?** If the middleware also does not send a response, the request may hang.

**How is error middleware different?** It has four parameters: err, req, res, next.

**Can middleware be route-specific?** Yes, pass it before a route handler, e.g. `app.get('/profile', authenticate, handler)`.

**Express 5 vs 4?** Express 5 automatically forwards rejected promises returned by handlers to error handling; Express 4 generally requires explicit forwarding.
