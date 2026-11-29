---
title: Checking PostgreSQL write permissions before a realtime server starts
description: Give a collaboration server a small set of product database writes, then verify its effective grants before accepting clients.
date: 2026-11-29
category: Engineering
author: Breatic team
---

A copied Project should become available after its Space documents have finished copying. In Breatic, the collaboration server marks that completion in a product database row. That write needs one timestamp column. Giving the same connection permission to update every Project column would also let an accidental query change its name or ownership.

The realtime server has several legitimate product database writes, so a read-only login would prevent it from doing its job. We gave its product database connection a separate login, defined the writes it needs, and made the server check PostgreSQL's effective permissions before accepting clients.

## Describe the writes the service needs

The current [write scope](https://github.com/orime-org/breatic/blob/6232e0a16267c02e63bd7f920250949e2d83ec46/packages/core/src/db/collab-write-scope.ts) covers four product tables:

| Table | Insert | Columns it may update |
| --- | --- | --- |
| `project_activities` | Yes | `restored` |
| `account_activity_events` | Yes | None |
| `project_edits` | Yes | `last_edited_at` |
| `projects` | No | `duplicate_completed_at` |

The connection can read product tables for its work, including authorization. Its writes are limited to this list. Application authorization still determines which Project a request may act on. The separate document-store connection is outside this particular permission check.

PostgreSQL can express the Project completion permission directly:

```sql
GRANT UPDATE (duplicate_completed_at) ON projects TO collab_writer;
```

The [migration](https://github.com/orime-org/breatic/blob/6232e0a16267c02e63bd7f920250949e2d83ec46/packages/core/src/db/migrations/0146_collab_writer_role.sql) puts these grants on a `NOLOGIN` role. The service's own login inherits that role. Default privileges give it read access to tables created later by the same migration owner, while new writes still require an explicit grant and a corresponding scope change.

## Check extra permissions as well as missing ones

A startup probe that performs the required writes would also succeed with a database-owner account. It would prove that the service can work, while leaving its excess authority unnoticed.

Our [catalog checker](https://github.com/orime-org/breatic/blob/6232e0a16267c02e63bd7f920250949e2d83ec46/packages/core/src/infra/write-scope-check.ts) compares the connection's actual permissions with the declared scope. Missing permissions and additional permissions both produce violations.

For an allowed table, the checker tests table-level `UPDATE` separately from each column. This matters because PostgreSQL's `has_column_privilege` also succeeds when a table-level grant covers the column. Checking only the permitted timestamp would therefore miss a broader grant. [PostgreSQL privilege inquiry functions](https://www.postgresql.org/docs/16/functions-info.html#FUNCTIONS-INFO-ACCESS-TABLE)

A useful negative case in a disposable test database is to add an unrelated permission:

```sql
-- Deliberately broaden the test login, then run the startup check.
GRANT UPDATE (email) ON users TO collab_app;
```

The login can still perform all its required work. The scope check now reports an unexpected write on `users`, and the server refuses to start. Removing a required grant should fail the check too.

## Look beyond the four tables

The checker enumerates objects through `pg_catalog` and asks PostgreSQL about the current connection's privileges. It also examines views, materialized views, foreign tables, and ordinary tables in other non-system schemas. Otherwise, an extra write outside the expected table list could escape the comparison.

It rejects delete, truncate, trigger, and reference privileges; writable sequences; unexpected role memberships; administrative role attributes; and permission to create objects in a schema or the database. These checks make the expected setup explicit rather than inferring it from the login's name.

Functions and rules need attention too. A `SECURITY DEFINER` function runs with its owner's authority, and a rule on a writable table can run as that table's owner. Our check is deliberately conservative: it rejects non-system security-definer functions and relevant write rules instead of attempting to prove every function or rule safe.

## Run the check on the pool the application uses

There is a configuration detail that matters as much as the grants. Breatic's shared core library creates its product database pool from `DATABASE_URL`. Giving an isolated authentication probe a different URL would leave that shared pool unchanged.

The collaboration process therefore [sets the environment it passes to core](https://github.com/orime-org/breatic/blob/6232e0a16267c02e63bd7f920250949e2d83ec46/packages/collab/src/collab-core-env.ts) from `COLLAB_DATABASE_URL` before initialization. Its normal product queries, database health check, and startup permission check then use the same login.

The [startup entry](https://github.com/orime-org/breatic/blob/6232e0a16267c02e63bd7f920250949e2d83ec46/packages/collab/src/index.ts#L200) calls the checker before starting the Hocuspocus server. If the connection has the wrong permissions, it logs the violations and exits. A correct connection string in a configuration file is only useful when the application's actual pool uses it.

## Keep role administration separate from table migrations

A restricted application account may have permission to migrate its own tables without having `CREATEROLE`. Role creation and table migration then need separate deployment steps: an administrator initializes the role and login, while the existing table owner applies the original table migrations and grants.

Keeping that owner matters for `ALTER DEFAULT PRIVILEGES`, which applies to objects that account creates later. Switching all table migrations to an administrator just to get past role creation would change that relationship.

This check runs at startup. PostgreSQL grants can change while the process is running, so after changing them, rerun the verification or restart the service so its startup guard evaluates the new state.

The implementation above is from [Breatic v0.0.38](https://github.com/orime-org/breatic/releases/tag/v0.0.38), at the fixed source revision linked throughout the article.
