---
name: gaussdb-transaction-control
description: GaussDB/openGauss transaction control statements reference (BEGIN, COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION, 2PC, SET CONSTRAINTS, SET ROLE, SET SESSION AUTHORIZATION)
type: reference
---

# GaussDB Transaction Control Syntax Reference

Source: GaussDB SQL Reference Guide V2.0-8.x, sections 7.12.8.1, 7.12.9.7, 7.12.9.8, 7.12.17.3, 7.12.18.5, 7.12.18.10 – 7.12.18.12, 7.12.19.1, 7.12.19.6 – 7.12.19.9, 7.12.19.14.

## GaussDB-Specific Transaction Notes (read first)

- **Supported isolation levels**: only `READ COMMITTED` and `REPEATABLE READ` are truly implemented. `READ UNCOMMITTED` is treated as `READ COMMITTED`; `SERIALIZABLE` is **not** implemented and silently degrades to `REPEATABLE READ` (no SSI predicate-locking layer).
- **No `WITH CONSISTENT SNAPSHOT`**: this MySQL/InnoDB clause is **not** part of GaussDB syntax. A consistent snapshot is obtained via `START TRANSACTION ISOLATION LEVEL REPEATABLE READ` (or `BEGIN ISOLATION LEVEL REPEATABLE READ`).
- **Autocommit**: a session not inside an explicit `BEGIN`/`START TRANSACTION` block auto-commits each statement. GaussDB also auto-commits when a simple query (no `BEGIN`) is issued.
- **Implicit commit**: DDL statements (CREATE/ALTER/DROP, COMMENT, etc.) run inside a transaction block cause an implicit commit before execution in many compatibility modes.
- **2PC is distributed/maintenance only**: `PREPARE TRANSACTION` / `COMMIT PREPARED` / `ROLLBACK PREPARED` require the GUC `xc_maintenance_mode = on` (maintenance mode) and must be executed by the initial user or a system administrator. Ordinary users should not use them.
- **`SET TRANSACTION` scope**: `LOCAL` (current txn), `SESSION` (current session; B-mode only with `b_format_behavior_compat_options=set_session_transaction`), `GLOBAL` (all new sessions of the DB; B-mode only). `SET SESSION CHARACTERISTICS AS TRANSACTION` is the cross-mode way to set session defaults.
- **Isolation level is sticky**: once the first DML (SELECT/INSERT/DELETE/UPDATE/FETCH/COPY) runs in the transaction, the isolation level cannot be changed again for that transaction.

## BEGIN

```sql
-- Anonymous block form (stored-procedure block)
[DECLARE [declare_statements]]
BEGIN
    execution_statements
END;
/

-- Transaction-start form
BEGIN [ WORK | TRANSACTION ]
[
    {
        ISOLATION LEVEL { READ COMMITTED | READ UNCOMMITTED | SERIALIZABLE | REPEATABLE READ }
        | { READ WRITE | READ ONLY }
    } [, ...]
];
```

**Parameters:**
- `WORK | TRANSACTION` — optional keyword, no effect.
- `ISOLATION LEVEL` — see GaussDB-Specific Notes above.
- `READ WRITE | READ ONLY` — transaction access mode.

**Constraints:**
- The anonymous-block form (`BEGIN ... END; /`) is for PL/SQL-style blocks and is distinct from the transaction-start `BEGIN;`.
- `SERIALIZABLE` degrades to `REPEATABLE READ`.
- `READ UNCOMMITTED` is treated as `READ COMMITTED`.

**Example:**
```sql
-- Default transaction
BEGIN;
INSERT INTO tbl_test1 VALUES (4,4);
END;

-- Repeatable-read transaction
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT * FROM tbl_test1;
END;

-- Anonymous block
BEGIN
    dbe_output.print_line('Hello');
END;
/
```

## START TRANSACTION

```sql
START TRANSACTION
[
    {
        ISOLATION LEVEL { READ COMMITTED | READ UNCOMMITTED | SERIALIZABLE | REPEATABLE READ }
        | { READ WRITE | READ ONLY }
    } [, ...]
];

-- Equivalent BEGIN form
BEGIN [ WORK | TRANSACTION ]
[
    {
        ISOLATION LEVEL { READ COMMITTED | SERIALIZABLE | REPEATABLE READ | READ UNCOMMITTED }
        | { READ WRITE | READ ONLY }
    } [, ...]
];
```

**Parameters:** same as `BEGIN` transaction-start form.

**Constraints:**
- Using `START TRANSACTION` puts the session into a non-autocommit state until `COMMIT` or `ROLLBACK`; autocommit is restored only after the transaction ends.
- `WITH CONSISTENT SNAPSHOT` is **not supported** — do not emit it.

**Example:**
```sql
START TRANSACTION;
SELECT * FROM tpcds.reason;
END;

START TRANSACTION ISOLATION LEVEL READ COMMITTED READ WRITE;
SELECT * FROM tpcds.reason;
COMMIT;
```

## COMMIT | END

```sql
{ COMMIT | END } [ WORK | TRANSACTION ];
```

**Parameters:**
- `WORK | TRANSACTION` — optional keyword, no effect.

**Constraints:**
- Must be executed by the transaction initiator or a system administrator; the commit can be in a different session from the one that started the transaction.

**Example:**
```sql
START TRANSACTION;
INSERT INTO tpcds.customer_demographics_t2 VALUES(1,'M','U','DOCTOR DEGREE',1200,'GOOD',1,0,0);
COMMIT;
```

## ROLLBACK

```sql
ROLLBACK [ WORK | TRANSACTION ];
```

**Parameters:**
- `WORK | TRANSACTION` — optional keyword, no effect.

**Constraints:**
- If no transaction is in progress, `ROLLBACK` emits a `NOTICE` (not an error).

**Example:**
```sql
START TRANSACTION;
ALTER TABLE test ADD COLUMN score int;
ROLLBACK;
-- schema restored to pre-transaction state
```

## SAVEPOINT

```sql
SAVEPOINT savepoint_name;
```

**Parameters:**
- `savepoint_name` — name of the new savepoint.

**Constraints:**
- If a new savepoint reuses an existing name, the old one is kept but only the newest is accessible until released.
- Recommended to `RELEASE SAVEPOINT` promptly; deeply nested savepoints (>10000) may cause resource pressure.
- On distributed nodes, sub-transactions exiting or `COPY FROM` creating a new table may auto-rollback to the savepoint.

**Example:**
```sql
START TRANSACTION;
INSERT INTO table1 VALUES (1);
SAVEPOINT my_savepoint;
INSERT INTO table1 VALUES (2);
ROLLBACK TO SAVEPOINT my_savepoint;
INSERT INTO table1 VALUES (3);
COMMIT;
-- result: rows 1 and 3 (row 2 rolled back)
```

## RELEASE SAVEPOINT

```sql
RELEASE [ SAVEPOINT ] savepoint_name;
```

**Parameters:**
- `savepoint_name` — name of the savepoint to delete.

**Constraints:**
- Releasing an undefined savepoint raises an error.
- Cannot release a savepoint while in a rolled-back state.
- If multiple savepoints share a name, only the most recent is released.
- Releasing a savepoint also destroys all savepoints created after it.

**Example:**
```sql
START TRANSACTION;
INSERT INTO tpcds.table1 VALUES (3);
SAVEPOINT my_savepoint;
INSERT INTO tpcds.table1 VALUES (4);
RELEASE SAVEPOINT my_savepoint;
COMMIT;
```

## ROLLBACK TO SAVEPOINT

```sql
ROLLBACK [ WORK | TRANSACTION ] TO [ SAVEPOINT ] savepoint_name;
```

**Parameters:**
- `WORK | TRANSACTION` — optional keyword, no effect.
- `savepoint_name` — savepoint to roll back to.

**Constraints:**
- Rolling back to an undefined savepoint raises an error.
- Cursors opened in the rolled-back segment are closed; cursor position from a `FETCH` before the savepoint is preserved.
- The savepoint remains valid and can be rolled back to again.
- Use `RELEASE SAVEPOINT` to delete a savepoint (rolling back does not delete it).

**Example:**
```sql
START TRANSACTION;
SAVEPOINT my_savepoint;
ROLLBACK TO SAVEPOINT my_savepoint;
DECLARE foo CURSOR FOR SELECT 1 UNION SELECT 2;
SAVEPOINT foo;
FETCH 1 FROM foo;          -- returns 1
ROLLBACK TO SAVEPOINT foo;
FETCH 1 FROM foo;          -- returns 2
RELEASE SAVEPOINT my_savepoint;
COMMIT;
```

## SET TRANSACTION

```sql
{ SET [ LOCAL | SESSION | GLOBAL ] TRANSACTION
  | SET SESSION CHARACTERISTICS AS TRANSACTION }
{
    ISOLATION LEVEL { READ COMMITTED | READ UNCOMMITTED | SERIALIZABLE | REPEATABLE READ }
    | { READ WRITE | READ ONLY }
};
```

**Parameters:**
- `LOCAL` — current transaction only.
- `SESSION` — current session only. `SET SESSION TRANSACTION` requires `sql_compatibility = 'B'` and GUC `b_format_behavior_compat_options = set_session_transaction`; otherwise use `SET SESSION CHARACTERISTICS AS TRANSACTION`.
- `GLOBAL` — all future sessions of the current database; B-mode only, takes effect for newly connected sessions.
- `SESSION CHARACTERISTICS` — equivalent to setting the session default (cross-mode).
- `ISOLATION LEVEL` — see GaussDB-Specific Notes.
- `READ WRITE | READ ONLY` — access mode.

**Constraints:**
- To set current-transaction properties, execute before any DML — once the first DML runs the isolation level is frozen for the transaction.
- `SET SESSION CHARACTERISTICS AS TRANSACTION ISOLATION LEVEL` takes effect only after the next `COMMIT`.
- `SERIALIZABLE` degrades to `REPEATABLE READ`.

**Example:**
```sql
-- B-compatible database
CREATE DATABASE my_compatible_db DBCOMPATIBILITY 'B';
\c my_compatible_db

START TRANSACTION;
SET LOCAL TRANSACTION ISOLATION LEVEL READ COMMITTED READ ONLY;
COMMIT;

-- Session default (requires set_session_behavior_compat_options)
SET b_format_behavior_compat_options TO set_session_transaction;
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED READ ONLY;

-- Global (B-mode only)
SET GLOBAL TRANSACTION ISOLATION LEVEL READ COMMITTED READ ONLY;
```

## SET CONSTRAINTS

```sql
SET CONSTRAINTS { ALL | { name } [, ...] } { DEFERRED | IMMEDIATE };
```

**Parameters:**
- `name` — constraint name (must exist in `pg_constraint`).
- `ALL` — all constraints.
- `DEFERRED` — check constraints at transaction commit.
- `IMMEDIATE` — check constraints at each statement.

**Constraints:**
- Only affects constraints that are `DEFERRABLE INITIALLY DEFERRED` / `DEFERRABLE INITIALLY IMMEDIATE` / `NOT DEFERRABLE`.
- Only meaningful inside a transaction block; issued outside a `START TRANSACTION`/`COMMIT` pair it has no effect.
- Switching a constraint from `DEFERRED` to `IMMEDIATE` triggers immediate checking of pending data; violations abort the statement (and the constraint stays in its prior mode).
- Cannot force a non-deferrable constraint into deferred mode.

**Example:**
```sql
SET CONSTRAINTS ALL DEFERRED;
SET CONSTRAINTS ALL IMMEDIATE;
```

## SET ROLE

```sql
-- Set current session user identity to a role
SET [ SESSION | LOCAL ] ROLE role_name PASSWORD 'password';

-- Reset to the session user
RESET ROLE;
```

**Parameters:**
- `SESSION` (default) — applies to current session.
- `LOCAL` — current transaction only.
- `role_name` — existing role/user name.
- `password` — role password (required for security).

**Constraints:**
- The current session user must be a member of `role_name`, or be a system administrator (who may set any role).
- `SET ROLE` drops privileges not granted via the target role (for `INHERITS` roles) — effectively restricts to the target role's privileges.
- Ordinary users should not pass passwords in SQL directly; `gs_dump`/`gs_dumpall` use this statement internally.

**Example:**
```sql
SELECT SESSION_USER, CURRENT_USER;   -- omm | omm
CREATE ROLE paul PASSWORD '********';
SET ROLE paul PASSWORD '********';
SELECT SESSION_USER, CURRENT_USER;   -- omm | paul
RESET ROLE;
DROP USER paul;
```

## SET SESSION AUTHORIZATION

```sql
-- Set both session and current user identity
SET [ SESSION | LOCAL ] SESSION AUTHORIZATION role_name PASSWORD 'password';

-- Reset to the originally authenticated user
{ SET [ SESSION | LOCAL ] SESSION AUTHORIZATION DEFAULT
  | RESET SESSION AUTHORIZATION };
```

**Parameters:**
- `SESSION` / `LOCAL` — scope (session or current transaction).
- `role_name` — existing user name.
- `password` — user password (required).
- `DEFAULT` — reset to the originally authenticated user.

**Constraints:**
- Only the initial session user or a system administrator may change the session user identity.
- Unlike `SET ROLE`, this changes **both** `SESSION_USER` and `CURRENT_USER`.

**Example:**
```sql
SELECT SESSION_USER, CURRENT_USER;                -- omm | omm
CREATE ROLE paul PASSWORD '********';
SET SESSION AUTHORIZATION paul PASSWORD '********';
SELECT SESSION_USER, CURRENT_USER;                -- paul | paul
RESET SESSION AUTHORIZATION;
SELECT SESSION_USER, CURRENT_USER;                -- omm | omm
DROP USER paul;
```

## PREPARE TRANSACTION (Two-Phase Commit)

```sql
PREPARE TRANSACTION transaction_id;
```

**Parameters:**
- `transaction_id` — identifier for later `COMMIT PREPARED`/`ROLLBACK PREPARED`. Must not duplicate an in-use prepared transaction id. Max 200 bytes; written as a string literal.

**Constraints (GaussDB-specific):**
- Distributed/maintenance only: requires GUC `xc_maintenance_mode = on`; must be run by the initial user or a system administrator. Ordinary users must not use it.
- Requires `max_prepared_transactions > 0` in `gaussdb.conf`, otherwise the statement is rejected.
- Once prepared, the transaction is detached from the originating session and survives crash recovery; it lives only in memory and is committed/recovered later.
- From the originating session's perspective, `PREPARE TRANSACTION` behaves like `ROLLBACK`: the current transaction is no longer active.
- If `PREPARE TRANSACTION` fails, the database issues a `ROLLBACK` and the transaction is cancelled.

**Example:**
```sql
BEGIN;
PREPARE TRANSACTION 'trans_test';
ROLLBACK PREPARED 'trans_test';
```

## COMMIT PREPARED (Two-Phase Commit)

```sql
COMMIT PREPARED transaction_id [ WITH commit_sequence_number ];
```

**Parameters:**
- `transaction_id` — the prepared transaction's identifier (must not collide with any currently in-use prepared id).
- `commit_sequence_number` — optional 64-bit unsigned CSN.

**Constraints:**
- Maintenance mode (`xc_maintenance_mode = on`) required; run by the initial user or a system administrator.
- Must be in a different session from the one that prepared the transaction.
- Distributed-database auto-maintenance should use this feature rather than manual invocation.

**Example:**
```sql
BEGIN;
PREPARE TRANSACTION 'trans_test';
CREATE TABLE item1(id int);
COMMIT PREPARED 'trans_test';
DROP TABLE item1;
```

## ROLLBACK PREPARED (Two-Phase Commit)

```sql
ROLLBACK PREPARED transaction_id ;
```

**Parameters:**
- `transaction_id` — the prepared transaction's identifier.

**Constraints:**
- Maintenance mode (`xc_maintenance_mode = on`) required; run by the initial user or a system administrator.
- Must be in a different session from the one that prepared the transaction.

**Example:**
```sql
BEGIN;
PREPARE TRANSACTION 'trans_test';
ROLLBACK PREPARED 'trans_test';
```

## Common Validation Issues

| Issue | Example | Fix |
|-------|---------|-----|
| Using `WITH CONSISTENT SNAPSHOT` | `START TRANSACTION WITH CONSISTENT SNAPSHOT` | Drop the clause; use `ISOLATION LEVEL REPEATABLE READ` |
| Expecting true SERIALIZABLE | `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE` | Silently degrades to REPEATABLE READ — do not rely on SSI guarantees |
| 2PC by ordinary user | `PREPARE TRANSACTION 'x'` without maintenance mode | Set `xc_maintenance_mode=on`; run as initial user/sysadmin |
| SET TRANSACTION after DML | `BEGIN; SELECT ...; SET LOCAL TRANSACTION ...` | Move `SET TRANSACTION` before the first DML |
| SET SESSION TRANSACTION in non-B DB | `SET SESSION TRANSACTION ...` in PG/A mode | Use `SET SESSION CHARACTERISTICS AS TRANSACTION` instead, or switch to B-mode DB |

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\gaussdb-sql-guide-2026.md` — sections 7.12.8.1 (BEGIN), 7.12.9.7 (COMMIT|END), 7.12.9.8 (COMMIT PREPARED), 7.12.17.3 (PREPARE TRANSACTION), 7.12.18.5 (RELEASE SAVEPOINT), 7.12.18.10 (ROLLBACK), 7.12.18.11 (ROLLBACK PREPARED), 7.12.18.12 (ROLLBACK TO SAVEPOINT), 7.12.19.1 (SAVEPOINT), 7.12.19.6 (SET CONSTRAINTS), 7.12.19.7 (SET ROLE), 7.12.19.8 (SET SESSION AUTHORIZATION), 7.12.19.9 (SET TRANSACTION), 7.12.19.14 (START TRANSACTION).
