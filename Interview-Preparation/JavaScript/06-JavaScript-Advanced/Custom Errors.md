# Custom Errors

## Overview
Custom errors extend the built-in Error class to represent meaningful application failures. They allow callers to distinguish validation, network and business errors instead of relying on message strings.

```js
class ValidationError extends Error {
  constructor(message, field, options) {
    super(message, options);
    this.name = 'ValidationError';
    this.field = field;
  }
}
function validate(email) {
  if (!email.includes('@')) throw new ValidationError('Invalid email', 'email');
}
try { validate('abc'); }
catch (error) {
  if (error instanceof ValidationError) console.log(error.field);
  else throw error;
}
```
## Wrapping errors
```js
try { await loadUsers(); }
catch (cause) { throw new Error('Unable to load users', { cause }); }
```
The cause option preserves the original failure for debugging.

## Practical frontend use
Use typed errors for API failures, validation messages and retry decisions. Check response.ok because fetch does not reject solely for HTTP error statuses. React Error Boundaries handle descendant rendering errors, not arbitrary async callbacks or event handlers.

## Important Points to Remember
- Prefer throwing Error instances over strings.
- Preserve causes and avoid swallowing unexpected errors.
- instanceof can fail across realms; stable error codes may help at API boundaries.
- Do not expose sensitive server error details to users.

## Common Follow-up Questions
**Does throw inside async reject the returned promise?** Yes.

**Why extend Error?** To preserve standard error behavior while adding meaningful type and metadata.
