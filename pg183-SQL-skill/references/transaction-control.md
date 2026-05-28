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

### Parameters
| Parameter | Description |
|-----------|-------------|
| `WORK` | Optional keyword, no effect |
| `TRANSACTION` | Optional keyword, no effect |
| `AND CHAIN` | Start new transaction with same characteristics |
| `AND NO CHAIN` | No new transaction started (default) |

### Constraints
- Issuing ABORT outside a transaction block emits a warning and has no effect
- Cannot abort inside a subtransaction without proper savepoint handling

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

**Purpose**: Commit the current transaction (same as COMMIT)

### Synopsis
```sql
END [ WORK | TRANSACTION ] [ AND [ NO ] CHAIN ]
```

### Notes
- Same as COMMIT command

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