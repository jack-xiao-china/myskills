# Transaction Control Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-begin.html

---

## ABORT

**Purpose**: Abort the current transaction (PostgreSQL extension, identical to ROLLBACK)

### Synopsis
```sql
ABORT [ WORK | TRANSACTION ] [ AND [ NO ] CHAIN ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `WORK` | Optional keyword, no effect |
| `TRANSACTION` | Optional keyword, no effect |
| `AND CHAIN` | Start a new transaction immediately with the same characteristics (see SET TRANSACTION) as the just finished one |
| `AND NO CHAIN` | No new transaction is started (default) |

### Key Constraints
- ABORT is a PostgreSQL extension present for historical reasons; it is behaviorally identical to the standard SQL command `ROLLBACK`. Prefer `ROLLBACK` for standard-compliant code.
- Not specified in the SQL standard; use `ROLLBACK` for portability.
- Issuing ABORT outside a transaction block emits a warning and otherwise has no effect.
- `AND CHAIN` outside a transaction block is an error.
- Use `COMMIT` to successfully terminate a transaction; ABORT discards all updates made by the transaction.

### Examples
```sql
-- Abort all changes in the current transaction
ABORT;
```

---

## BEGIN

**Purpose**: Start a transaction block

### Synopsis
```sql
BEGIN [ WORK | TRANSACTION ] [ transaction_mode [, ...] ]
```

where transaction_mode can be:
```sql
ISOLATION LEVEL { SERIALIZABLE | REPEATABLE READ | READ COMMITTED | READ UNCOMMITTED }
READ WRITE | READ ONLY
[ NOT ] DEFERRABLE
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `WORK` | Optional keyword, no effect |
| `TRANSACTION` | Optional keyword, no effect |
| `ISOLATION LEVEL` | Set transaction isolation level |
| `READ WRITE` | Transaction can write (default) |
| `READ ONLY` | Transaction cannot write |
| `DEFERRABLE` | Deferred serializable transaction |
| `NOT DEFERRABLE` | Non-deferred (default) |

### Isolation Levels
| Level | Description |
|-------|-------------|
| `READ UNCOMMITTED` | Can see uncommitted changes (treated as READ COMMITTED) |
| `READ COMMITTED` | Can see committed changes from other transactions (default) |
| `REPEATABLE READ` | Consistent snapshot within transaction |
| `SERIALIZABLE` | Strictest isolation, prevents all concurrency issues |

### Constraints
- Transaction modes must be first statement in transaction
- DEFERRABLE only valid for SERIALIZABLE READ ONLY transactions
- Must be followed by COMMIT or ROLLBACK

---

## COMMIT

**Purpose**: Commit the current transaction

### Synopsis
```sql
COMMIT [ WORK | TRANSACTION ] [ AND [ NO ] CHAIN ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `WORK` | Optional keyword, no effect |
| `TRANSACTION` | Optional keyword, no effect |
| `AND CHAIN` | Start new transaction with same characteristics |
| `AND NO CHAIN` | No new transaction started (default) |

### Constraints
- COMMIT outside transaction emits warning but does no harm
- COMMIT AND CHAIN outside transaction is an error
- All changes become visible to others and durable

---

## COMMIT PREPARED

**Purpose**: Commit a transaction prepared for two-phase commit

### Synopsis
```sql
COMMIT PREPARED transaction_id
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `transaction_id` | Transaction identifier of prepared transaction |

### Constraints
- Must be same user as original transaction or superuser
- Cannot execute inside a transaction block
- Requires max_prepared_transactions > 0
- Prepared transactions listed in pg_prepared_xacts

---

## END

**Purpose**: Commit the current transaction (PostgreSQL extension, equivalent to COMMIT)

### Synopsis
```sql
END [ WORK | TRANSACTION ] [ AND [ NO ] CHAIN ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `WORK` | Optional keyword, no effect |
| `TRANSACTION` | Optional keyword, no effect |
| `AND CHAIN` | Start a new transaction immediately with the same characteristics (see SET TRANSACTION) as the just finished one |
| `AND NO CHAIN` | No new transaction is started (default) |

### Key Constraints
- END is a PostgreSQL extension that provides functionality equivalent to `COMMIT`, which is specified in the SQL standard. Prefer `COMMIT` for standard-compliant code.
- Not specified in the SQL standard; provided as a convenience alias only.
- All changes made by the transaction become visible to others and are guaranteed to be durable if a crash occurs.
- Issuing END when not inside a transaction does no harm, but it will provoke a warning message.
- `AND CHAIN` outside a transaction block is an error.
- Use `ROLLBACK` to abort a transaction.

### Examples
```sql
-- Commit the current transaction and make all changes permanent
END;
```

---

## ROLLBACK

**Purpose**: Abort the current transaction

### Synopsis
```sql
ROLLBACK [ WORK | TRANSACTION ] [ AND [ NO ] CHAIN ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `WORK` | Optional keyword, no effect |
| `TRANSACTION` | Optional keyword, no effect |
| `AND CHAIN` | Start new transaction with same characteristics |
| `AND NO CHAIN` | No new transaction started (default) |

### Constraints
- Discards all updates made by the transaction
- ROLLBACK outside transaction emits warning, no effect
- ROLLBACK AND CHAIN outside transaction is an error

---

## ROLLBACK PREPARED

**Purpose**: Roll back a prepared transaction

### Synopsis
```sql
ROLLBACK PREPARED transaction_id
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `transaction_id` | Transaction identifier of prepared transaction |

### Constraints
- Must be same user as original transaction or superuser
- Cannot execute inside a transaction block
- Requires max_prepared_transactions > 0

---

## ROLLBACK TO SAVEPOINT

**Purpose**: Roll back to a savepoint

### Synopsis
```sql
ROLLBACK [ WORK | TRANSACTION ] TO [ SAVEPOINT ] savepoint_name
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `WORK` | Optional keyword, no effect |
| `TRANSACTION` | Optional keyword, no effect |
| `SAVEPOINT` | Optional keyword |
| `savepoint_name` | Savepoint to roll back to |

### Behavior
- Rolls back all commands after the savepoint
- Starts new subtransaction at same transaction level
- Savepoint remains valid for future rollback
- Implicitly destroys all savepoints established after named savepoint

### Constraints
- Savepoint must exist or error is raised
- Cursors opened inside savepoint are closed when rolled back
- Cursor positions from FETCH/MOVE inside savepoint are NOT rolled back

---

## SAVEPOINT

**Purpose**: Define a new savepoint within the current transaction

### Synopsis
```sql
SAVEPOINT savepoint_name
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `savepoint_name` | Name for the new savepoint |

### Constraints
- Must be inside a transaction block
- If same name exists, older savepoint becomes inaccessible until newer is released
- Multiple savepoints allowed per transaction

---

## RELEASE SAVEPOINT

**Purpose**: Release (destroy) a savepoint

### Synopsis
```sql
RELEASE [ SAVEPOINT ] savepoint_name
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `SAVEPOINT` | Optional keyword |
| `savepoint_name` | Savepoint to release |

### Behavior
- Destroys savepoint, keeping effects of commands after it
- Releasing newer savepoint makes older same-named savepoint accessible again

### Constraints
- Savepoint must exist or error is raised
- Cannot release a savepoint that has been rolled back to

---

## PREPARE TRANSACTION

**Purpose**: Prepare transaction for two-phase commit

### Synopsis
```sql
PREPARE TRANSACTION transaction_id
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `transaction_id` | Identifier for the prepared transaction |

### Constraints
- Requires max_prepared_transactions > 0
- Cannot execute inside a transaction block
- Transaction enters "prepared" state, waiting for COMMIT PREPARED or ROLLBACK PREPARED
- Must be same user or superuser to complete

---

## START TRANSACTION

**Purpose**: Start a transaction (same as BEGIN)

### Synopsis
```sql
START TRANSACTION [ transaction_mode [, ...] ]
```

where transaction_mode is same as BEGIN.

### Notes
- Same as BEGIN command

---

## SET TRANSACTION

**Purpose**: Set transaction characteristics for current transaction

### Synopsis
```sql
SET TRANSACTION [ transaction_mode [, ...] ]
SET SESSION CHARACTERISTICS AS TRANSACTION [ transaction_mode [, ...] ]
```

where transaction_mode is:
```sql
ISOLATION LEVEL { SERIALIZABLE | REPEATABLE READ | READ COMMITTED | READ UNCOMMITTED }
READ WRITE | READ ONLY
[ NOT ] DEFERRABLE
```

### Constraints
- Must be first statement in transaction (before any queries)
- SET SESSION CHARACTERISTICS sets defaults for future transactions

---

## SET CONSTRAINTS

**Purpose**: Set constraint check timing for the current transaction

### Synopsis
```sql
SET CONSTRAINTS { ALL | name [, ...] } { DEFERRED | IMMEDIATE }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `ALL` | Change the mode of all deferrable constraints in the current transaction |
| `name` | Name of a specific deferrable constraint to change; may be schema-qualified. Multiple names allowed, comma-separated |
| `DEFERRED` | Defer constraint checking until transaction commit |
| `IMMEDIATE` | Check constraints at the end of each statement (default mode per constraint's initial characteristic) |

### Key Constraints
- Affects only the current transaction. Issuing `SET CONSTRAINTS` outside a transaction block emits a warning and otherwise has no effect.
- Only affects constraints declared `DEFERRABLE INITIALLY DEFERRED` or `DEFERRABLE INITIALLY IMMEDIATE`. Constraints declared `NOT DEFERRABLE` are always `IMMEDIATE` and are not affected by this command.
- When switching a constraint from `DEFERRED` to `IMMEDIATE`, the new mode takes effect retroactively: any outstanding data modifications that would have been checked at end-of-transaction are instead checked during execution of `SET CONSTRAINTS`. If any such constraint is violated, `SET CONSTRAINTS` fails (and does not change the constraint mode).
- Currently only `UNIQUE`, `PRIMARY KEY`, `REFERENCES` (foreign key), and `EXCLUDE` constraints are affected. `NOT NULL` and `CHECK` constraints are always checked immediately on row insert/update, not at end of statement.
- Non-deferrable uniqueness/exclusion constraints are also checked immediately, not at end of statement.
- "Constraint triggers" (triggers declared as constraint triggers) fire at the same time the associated constraint should be checked, so their firing is also controlled by this setting.
- Constraint names need not be unique within a schema (only per-table), so a non-qualified name may match multiple constraints; `SET CONSTRAINTS` then acts on all matches. For a non-schema-qualified name, once a match is found in some schema in the search path, schemas appearing later in the path are not searched.
- Must be used inside a transaction block to have any effect. Pair with savepoints for fine-grained control of constraint-check timing within subtransactions — see `testing/mvcc-concurrency.md` for savepoint/constraint-timing interaction scenarios.
- Compatibility: complies with the SQL standard, except that in PostgreSQL it does not apply to `NOT NULL`/`CHECK` constraints, and PostgreSQL checks non-deferrable uniqueness constraints immediately rather than at end of statement.

### Examples
```sql
-- Defer all deferrable constraints until commit
BEGIN;
SET CONSTRAINTS ALL DEFERRED;
INSERT INTO orders (id, customer_id) VALUES (1, 100);
-- FK to customers checked at commit, not here
INSERT INTO customers (id) VALUES (100);
COMMIT;

-- Force immediate check of a specific constraint mid-transaction
BEGIN;
SET CONSTRAINTS ALL DEFERRED;
INSERT INTO child (parent_id) VALUES (7);
-- Force check now; raises if parent row 7 missing
SET CONSTRAINTS child_parent_fk IMMEDIATE;
COMMIT;

-- Schema-qualified constraint name
SET CONSTRAINTS myschema.orders_customer_fk IMMEDIATE;
```

---

## Transaction Workflow Examples

### Basic Transaction
```sql
BEGIN;
INSERT INTO table1 VALUES (1);
UPDATE table2 SET col = 'value';
COMMIT;
```

### Transaction with Savepoint
```sql
BEGIN;
INSERT INTO table1 VALUES (1);
SAVEPOINT my_savepoint;
INSERT INTO table1 VALUES (2);
ROLLBACK TO SAVEPOINT my_savepoint;
INSERT INTO table1 VALUES (3);
COMMIT;
-- Only 1 and 3 are inserted
```

### Two-Phase Commit
```sql
-- Session 1
BEGIN;
INSERT INTO table1 VALUES (1);
PREPARE TRANSACTION 'txn_001';

-- Later, Session 2 (same user or superuser)
COMMIT PREPARED 'txn_001';
-- or
ROLLBACK PREPARED 'txn_001';
```

### Serializable Read Only Deferred
```sql
BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE;
SELECT * FROM large_table;
COMMIT;
```

---

## Key Limits and Constraints

| Constraint | Limit |
|------------|-------|
| Nested subtransactions | Limited by memory (~1000 practical limit) |
| Prepared transactions | max_preplied_transactions setting |
| Transaction ID length | 63 bytes max |
| Concurrent prepared transactions | max_preplied_transactions |

---

## See Also

- SELECT (for query execution)
- INSERT, UPDATE, DELETE, MERGE (for data modification)
- VACUUM (cannot run in transaction)
- pg_prepared_xacts system view