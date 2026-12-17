# Error Handling and Validation

## Overview

Validation checks untrusted input before business logic. Error handling converts failures into predictable responses without exposing internal details.

```js
// Express 5 example
app.post('/users', async (req, res) => {
  const { email } = req.body ?? {};
  if (typeof email !== 'string' || !email.includes('@')) {
    return res.status(400).json({ error: 'Invalid email' });
  }
  const user = await userService.create({ email });
  res.status(201).json(user);
});
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  console.error(err); // avoid logging secrets
  res.status(500).json({ error: 'Internal server error' });
});
```

The email check is deliberately simplified; use a schema validator such as Zod for real applications. Map known errors to appropriate statuses, including duplicate records to 409 and malformed JSON to 400.

## Important practices

Validate on the backend even if React validates forms. Limit body sizes, use parameterized database queries, and avoid exposing stack traces. Log request IDs for debugging. Use timeouts for external calls and retry only suitable transient failures with bounded backoff.

## Interview questions

**Why validate twice?** Frontend validation improves UX; backend validation enforces trust boundaries.

**How do you handle rejected promises?** Express 5 forwards returned promise rejections; in Express 4 use try/catch and next(err) or a wrapper.

**Should an uncaught exception be ignored?** No. Log safely and use a controlled shutdown and process supervisor rather than continuing in an unknown state.
