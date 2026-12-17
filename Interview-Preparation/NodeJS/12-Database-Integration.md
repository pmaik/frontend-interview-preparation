# Database Integration

## Overview

A Node backend usually reads and writes data through a database driver or ORM. The frontend should not directly access a private database using privileged credentials.

## SQL vs NoSQL

| SQL (PostgreSQL/MySQL) | Document database (MongoDB) |
|---|---|
| Tables and relations | Documents and collections |
| Joins and constraints | Flexible document modeling |
| Good for relational data | Useful for document-oriented access patterns |

Both can support transactions and indexes; choose based on access patterns and consistency requirements.

## PostgreSQL example

```bash
npm install pg
```

```js
const { Pool } = require('pg');
const pool = new Pool({ connectionString: process.env.DATABASE_URL });
async function findUser(id) {
  const { rows } = await pool.query(
    'SELECT id, name FROM users WHERE id = $1', [id]
  );
  return rows[0] ?? null;
}
```

Parameterized queries prevent SQL injection for values. A connection pool reuses connections rather than opening a new one per request. Keep credentials in environment variables or a secret manager, not frontend code or Git.

## Concepts to know

CRUD means Create, Read, Update, Delete. Indexes speed up suitable queries but add storage and write overhead. Transactions group operations so they succeed or fail together. For example, creating an order and updating inventory may need a transaction. Use one checked-out connection for all statements in a PostgreSQL transaction and release it afterward.

## Interview questions

**ORM vs driver?** A driver communicates with the database; an ORM provides higher-level mapping and query abstractions.

**How to avoid SQL injection?** Parameterized queries, input validation and least-privilege database accounts.

**How to debug slow APIs?** Measure database query duration, inspect query plans and indexes, check connection pool saturation and external calls before optimizing.

**How to connect frontend to database?** React calls a backend API; the backend validates, authorizes, queries the database and returns only required data.
