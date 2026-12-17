# REST API Development

## Overview

REST APIs expose resources through HTTP. A frontend calls these endpoints using fetch, Axios or a data-fetching library.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /users | List users |
| GET | /users/42 | Read one |
| POST | /users | Create |
| PUT | /users/42 | Replace |
| PATCH | /users/42 | Partial update |
| DELETE | /users/42 | Delete |

## Status codes

200 success, 201 created, 204 success without body, 400 invalid request, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 429 rate limited, 500 server error.

```js
// Express route; userService is an application-specific service
app.get('/users/:id', async (req, res) => {
  const user = await userService.findById(req.params.id);
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);
});
```

## Frontend integration

```js
const response = await fetch('/api/users/42');
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const user = await response.json();
```

Fetch does not reject automatically for HTTP 404 or 500. Design consistent error responses, validate input, enforce authorization and paginate large lists. Never expose sensitive database fields.

## Interview questions

**What is idempotency?** Repeating a request has the same intended server-side effect. GET, PUT and DELETE are defined as idempotent; POST generally is not.

**PUT vs PATCH?** PUT replaces a resource representation; PATCH applies partial changes.

**What is statelessness?** Each request contains the information needed to understand it; the server can still use databases and other persistent resources.
