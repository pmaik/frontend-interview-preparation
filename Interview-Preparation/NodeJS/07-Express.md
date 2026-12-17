# Express

## Overview

Express is a lightweight web framework for Node.js. It provides routing, middleware and helpers for HTTP requests and responses.

## Basic server

```bash
npm init -y
npm install express@5
```

```js
const express = require('express');
const app = express();
app.use(express.json());
app.get('/users/:id', (req, res) => {
  res.json({ id: req.params.id });
});
app.post('/users', (req, res) => {
  const { name } = req.body ?? {};
  if (typeof name !== 'string' || !name.trim()) {
    return res.status(400).json({ error: 'Name required' });
  }
  res.status(201).json({ name }); // demo only, no persistence
});
app.listen(3000);
```

| Input | Example | Access |
|---|---|---|
| Path parameter | /users/42 | req.params.id |
| Query parameter | /users?page=2 | req.query.page |
| JSON body | POST payload | req.body |

## Project structure

```text
src/
  routes/
  controllers/
  services/
  repositories/
  middleware/
  app.js
```

Routes map URLs to handlers; controllers handle HTTP; services implement business rules; repositories access data. Small apps do not need every layer.

## Interview questions

**Node vs Express?** Node is the runtime; Express is a framework running on Node.

**What is express.json()?** Middleware that parses JSON request bodies with matching content types.

**What is CORS?** A browser-enforced cross-origin access mechanism. Configure permitted origins on the backend; CORS is not authentication.
