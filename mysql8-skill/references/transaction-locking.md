# MySQL 8.4 Transactional and Locking Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.3

---

## 15.3.1 START TRANSACTION, COMMIT, and ROLLBACK

### START TRANSACTION / BEGIN

```sql
START TRANSACTION [transaction_characteristic [, transaction_characteristic] ...];

transaction_characteristic: {
    WITH CONSISTENT SNAPSHOT
  | READ WRITE
  | READ ONLY
}

BEGIN [WORK];
COMMIT [WORK] [AND [NO] CHAIN] [[NO] RELEASE];
ROLLBACK [WORK] [AND [NO] CHAIN] [[NO] RELEASE];
SET autocommit = {0 | 1};
```

**Options:**
- `WITH CONSISTENT SNAPSHOT`: establishes a consistent read view at statement start (InnoDB only). Only effective under REPEATABLE READ; ignored (with a warning) at other isolation levels. Does not change the isolation level.
- `READ WRITE` / `READ ONLY`: set the transaction access mode. Mutually exclusive. READ ONLY still allows DML on TEMPORARY tables; DDL is blocked for both permanent and temporary tables. READ ONLY enables InnoDB read-only optimizations.
- `WORK`: optional, no-op keyword for COMMIT/ROLLBACK/BEGIN.
- `AND CHAIN`: begin a new transaction immediately with the same isolation level and access mode.
- `AND NO CHAIN`: suppress chaining (useful when `completion_type` defaults to chaining).
- `RELEASE` / `AND NO RELEASE`: disconnect the client session after the transaction ends.
- `BEGIN` / `BEGIN WORK`: aliases of START TRANSACTION, but do not accept modifiers. Inside stored programs the parser treats `BEGIN` as a compound-statement block header — use `START TRANSACTION` there.

**Constraints:**
- Default autocommit is ON; each statement is atomic. With autocommit disabled (or after START TRANSACTION), changes are only durable after COMMIT.
- Starting a transaction implicitly commits any pending transaction (transactions cannot be nested) and releases table locks acquired via LOCK TABLES (but not a global read lock from FLUSH TABLES WITH READ LOCK).
- Statements listed in 15.3.3 (DDL, account management, LOAD DATA for NDB, administrative, replication control) cause an implicit commit and cannot be rolled back.
- Statements that cannot be rolled back (DDL such as CREATE/DROP/ALTER for databases, tables, stored routines) should not be mixed with transactional DML — a later ROLLBACK cannot undo them.
- Mixed-engine transactions are not guaranteed atomic; use SERIALIZABLE isolation or a single transactional engine.
- `ER_WARNING_NOT_COMPLETE_ROLLBACK` warning is raised when ROLLBACK is issued after modifying nontransactional tables — only transactional changes are undone.
- If `read_only` is enabled, `START TRANSACTION READ WRITE` requires the CONNECTION_ADMIN privilege (or deprecated SUPER).
- On a complete ROLLBACK, InnoDB releases all locks set by the transaction. On a single-statement error (e.g. duplicate key) within an active transaction, locks set by the failing statement are preserved.
- InnoDB deadlock → error `1213 (ER_LOCK_DEADLOCK)`, the entire transaction is rolled back. InnoDB lock wait timeout → error `1205 (ER_LOCK_WAIT_TIMEOUT)`; by default only the failing statement is rolled back (the transaction stays active), unless `innodb_rollback_on_timeout=ON` rolls back the whole transaction.
- In MySQL 8.4, BEGIN, COMMIT, and ROLLBACK are not affected by `--replicate-do-db` / `--replicate-ignore-db`.

**Example:**
```sql
START TRANSACTION WITH CONSISTENT SNAPSHOT, READ ONLY;
SELECT COUNT(*) FROM orders WHERE created >= '2025-01-01';
COMMIT;

-- autocommit-disabled workflow
SET autocommit = 0;
UPDATE account SET balance = balance - 100 WHERE id = 1;
UPDATE account SET balance = balance + 100 WHERE id = 2;
COMMIT AND CHAIN;
```

---

## 15.3.4 SAVEPOINT, ROLLBACK TO SAVEPOINT, and RELEASE SAVEPOINT

### SAVEPOINT / ROLLBACK TO SAVEPOINT / RELEASE SAVEPOINT

```sql
SAVEPOINT identifier;
ROLLBACK [WORK] TO [SAVEPOINT] identifier;
RELEASE SAVEPOINT identifier;
```

**Options:**
- `identifier`: savepoint name. Reusing a name in the same transaction deletes the old savepoint and sets a new one.
- `WORK`: optional keyword on ROLLBACK (no effect).

**Constraints:**
- `ROLLBACK TO SAVEPOINT` rolls back to the named savepoint without terminating the transaction. Row modifications made after the savepoint are undone, but InnoDB does **not** release row locks stored in memory after the savepoint was set (locks for newly inserted rows, carried by the transaction ID in the row, are released in the undo). Savepoints set later than the named one are deleted.
- `RELEASE SAVEPOINT` removes the named savepoint; no commit or rollback occurs. Errors with `1305 (42000): SAVEPOINT does not exist` if the name is unknown.
- COMMIT, or a ROLLBACK that does not name a savepoint, deletes all savepoints of the transaction.
- `ROLLBACK TO SAVEPOINT` errors with `1305 (42000)` if the named savepoint does not exist.
- A new savepoint level is created when a stored function is invoked or a trigger is activated; savepoints on previous levels are unavailable until the function/trigger returns.

**Example:**
```sql
START TRANSACTION;
INSERT INTO orders(id, total) VALUES (1001, 250.00);
SAVEPOINT sp_after_order;
INSERT INTO order_items(order_id, sku, qty) VALUES (1001, 'A1', 3);
-- undo just the order_items insert
ROLLBACK TO SAVEPOINT sp_after_order;
COMMIT;
```

---

## 15.3.5 LOCK INSTANCE FOR BACKUP and UNLOCK INSTANCE

### LOCK INSTANCE FOR BACKUP / UNLOCK INSTANCE

```sql
LOCK INSTANCE FOR BACKUP;
UNLOCK INSTANCE;
```

**Options:**
- Instance-level backup lock. Permits DML during an online backup while blocking operations that would produce an inconsistent snapshot.

**Constraints:**
- Requires the `BACKUP_ADMIN` privilege (auto-granted to holders of RELOAD during in-place upgrade to MySQL 8.4).
- Multiple sessions may hold a backup lock simultaneously.
- Blocked while the lock is held: file creation/rename/removal; REPAIR TABLE, TRUNCATE TABLE, OPTIMIZE TABLE; account-management statements; InnoDB file operations not recorded in the redo log; PURGE BINARY LOGS.
- Permitted while the lock is held: DDL on user-created TEMPORARY tables; creation of binary log files.
- The lock is independent of transactional locks and of locks taken by `FLUSH TABLES ... WITH READ LOCK`, so sequences such as `LOCK INSTANCE FOR BACKUP; FLUSH TABLES ... WITH READ LOCK; UNLOCK TABLES; UNLOCK INSTANCE;` are valid.
- `lock_wait_timeout` controls how long the statement waits before giving up.
- The lock is released by UNLOCK INSTANCE or when the holding session terminates.

**Example:**
```sql
LOCK INSTANCE FOR BACKUP;
-- perform online backup / snapshot here
UNLOCK INSTANCE;
```

---

## 15.3.6 LOCK TABLES and UNLOCK TABLES

### LOCK TABLES / UNLOCK TABLES

```sql
LOCK {TABLE | TABLES}
    tbl_name [[AS] alias] lock_type
    [, tbl_name [[AS] alias] lock_type] ...

lock_type: {
    READ [LOCAL]
  | WRITE
  | [LOW_PRIORITY] WRITE
}

UNLOCK {TABLE | TABLES};
```

**Lock Types:**
- `READ`: holder can read (not write); multiple sessions can hold a READ lock concurrently; other sessions can read without locking.
- `READ LOCAL`: same as READ for InnoDB; for MyISAM enables concurrent (nonconflicting) INSERTs from other sessions. Cannot be used if external processes will modify the database while the lock is held.
- `WRITE`: holder can read and write; only the holding session can access the table; other sessions' lock requests block. WRITE normally has higher priority than READ.
- `LOW_PRIORITY WRITE`: deprecated; lower-priority write lock.

**Options:**
- `AS alias`: lock the table under an alias. If statements refer to the table by an alias, you must lock it with that same alias; conversely, locking with an alias forces statements to use that alias. A table can be locked multiple times in one statement under different aliases (e.g. `LOCK TABLE t WRITE, t AS t1 READ`).

**Constraints:**
- Requires the `LOCK TABLES` privilege and the `SELECT` privilege on each object to be locked.
- Locks are session-scoped: a session can only lock/release for itself, and only the locked tables (plus INFORMATION_SCHEMA tables and implicitly locked system tables) are accessible while locks are held. Referencing an unlocked table errors with `1100 (HY000): Table 't' was not locked with LOCK TABLES`.
- LOCK TABLES is not transaction-safe: it implicitly commits any active transaction before acquiring locks. UNLOCK TABLES implicitly commits any active transaction, but only if LOCK TABLES had acquired table locks (UNLOCK TABLES after FLUSH TABLES WITH READ LOCK does not commit).
- Starting a transaction (START TRANSACTION) implicitly performs UNLOCK TABLES. Other statements that cause an implicit commit (15.3.3) do **not** release table locks. ROLLBACK does not release table locks.
- For InnoDB transactional tables, prefer `SET autocommit = 0` (not START TRANSACTION) before LOCK TABLES, then COMMIT before UNLOCK TABLES, to avoid releasing the InnoDB internal table lock prematurely and risking deadlocks. With autocommit=1, InnoDB does not take the internal table lock at all.
- Foreign-key-related tables are implicitly opened and locked: shared read-only (READ) for FK checks, shared-nothing write (WRITE) for cascading updates.
- Tables used in triggers are locked implicitly; a READ request is promoted to WRITE if the table is modified inside a trigger.
- LOCK TABLES / UNLOCK TABLES cannot be used inside stored programs.
- `performance_schema` tables cannot be locked (except `setup_xxx` tables).
- Prohibited while a LOCK TABLES is in effect: CREATE TABLE, CREATE TABLE ... LIKE, CREATE VIEW, DROP VIEW, and DDL on stored functions/procedures/events.
- WRITE-lock holder may still run DROP TABLE / TRUNCATE TABLE; READ-lock holders may not.
- LOCK TABLES is permitted but ignored for TEMPORARY tables (the creating session can always access them freely).
- ALTER TABLE on a locked table may unlock it; re-lock before a second ALTER.
- For InnoDB, prefer row-level locking via `SELECT ... FOR UPDATE` / `FOR SHARE` over LOCK TABLES.

**Example:**
```sql
-- atomic read+update on a nontransactional table
LOCK TABLES trans READ, customer WRITE;
SELECT SUM(value) FROM trans WHERE customer_id = 42;
UPDATE customer SET total_value = @sum WHERE customer_id = 42;
UNLOCK TABLES;

-- alias locking for self-join
LOCK TABLE t WRITE, t AS t1 READ;
INSERT INTO t SELECT * FROM t AS t1;
UNLOCK TABLES;
```

---

## 15.3.7 SET TRANSACTION

### SET TRANSACTION

```sql
SET [GLOBAL | SESSION] TRANSACTION
    transaction_characteristic [, transaction_characteristic] ...

transaction_characteristic: {
    ISOLATION LEVEL level
  | access_mode
}

level: {
    REPEATABLE READ
  | READ COMMITTED
  | READ UNCOMMITTED
  | SERIALIZABLE
}

access_mode: {
    READ WRITE
  | READ ONLY
}
```

**Options:**
- `ISOLATION LEVEL level`: set the InnoDB transaction isolation level. At most one ISOLATION LEVEL clause per statement.
  - `REPEATABLE READ` — InnoDB default.
  - `READ COMMITTED`
  - `READ UNCOMMITTED`
  - `SERIALIZABLE`
- `READ WRITE` / `READ ONLY`: set the access mode. At most one access-mode clause per statement. READ ONLY still allows DML on TEMPORARY tables; DDL is blocked.
- `GLOBAL`: applies to all subsequent sessions (existing sessions unaffected); requires CONNECTION_ADMIN (or deprecated SUPER).
- `SESSION`: applies to all subsequent transactions in the current session; permitted inside a transaction but does not affect the current ongoing transaction.
- No keyword: applies to the next single transaction only; not permitted inside a transaction (errors with `1568 (25001): Transaction characteristics can't be changed while a transaction is in progress`).

**Constraints:**
- Equivalent runtime control via the `transaction_isolation` and `transaction_read_only` system variables (set with SET). Startup defaults via `--transaction-isolation=READ-UNCOMMITTED|READ-COMMITTED|REPEATABLE-READ|SERIALIZABLE` (dashes) and `--transaction-read-only=ON|OFF` (default OFF).
- Check current values: `SELECT @@GLOBAL.transaction_isolation, @@GLOBAL.transaction_read_only;` (or @@SESSION).
- InnoDB isolation behavior: REPEATABLE READ uses consistent (nonlocking) reads with next-key locks for locking reads; READ COMMITTED uses record locks (no gap locks) and non-repeatable reads; SERIALIZABLE converts plain SELECT to `LOCK IN SHARE MODE` (shared next-key locks), blocking phantom/inserts — effectively serializing via locking.
- MySQL has no Serializable Snapshot Isolation (SSI). Unlike PostgreSQL, which provides SSI for true serializable isolation without blocking, MySQL SERIALIZABLE is implemented with locks and can cause lock waits / deadlocks (`1213`) under concurrent access. When comparing MySQL vs PostgreSQL serializable behavior, expect MySQL to be more blocking and more prone to deadlocks under write/write or read/write contention.
- Access mode set via START TRANSACTION (READ WRITE/READ ONLY) overrides the session/next-transaction access mode for that single transaction.

**Example:**
```sql
-- global default for new sessions
SET GLOBAL TRANSACTION ISOLATION LEVEL READ COMMITTED, READ WRITE;

-- next transaction only
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
SELECT ... ;
COMMIT;
```

---

## 15.3.8 XA Transactions

### XA START / END / PREPARE / COMMIT / ROLLBACK / RECOVER

```sql
XA {START|BEGIN} xid [JOIN|RESUME];
XA END xid [SUSPEND [FOR MIGRATE]];
XA PREPARE xid;
XA COMMIT xid [ONE PHASE];
XA ROLLBACK xid;
XA RECOVER [CONVERT XID];
```

**Options:**
- `xid`: XA transaction identifier — `gtrid [, bqual [, formatID ]]`.
  - `gtrid`: global transaction identifier, string literal up to 64 bytes.
  - `bqual`: branch qualifier, string literal up to 64 bytes (default `''`).
  - `formatID`: unsigned integer identifying the format (default `1`).
  - `gtrid`/`bqual` may be quoted strings (`'ab'`), hex (`X'6162'`, `0x6162`), or bit values (`b'nnnn'`). Prefer hex to avoid character-set ambiguity.
- `JOIN`/`RESUME` on XA START: recognized but have no effect.
- `SUSPEND [FOR MIGRATE]` on XA END: recognized but has no effect.
- `ONE PHASE` on XA COMMIT: prepare+commit in one step (single-branch 1PC); the xid is not listed by XA RECOVER.
- `CONVERT XID` on XA RECOVER: return XID data in hexadecimal.

**XA Transaction States:**
1. `XA START xid` → ACTIVE state.
2. (issue transaction SQL statements)
3. `XA END xid` → IDLE state.
4. From IDLE:
   - `XA PREPARE xid` → PREPARED state (listed by XA RECOVER).
   - `XA COMMIT xid ONE PHASE` → terminates (2PC skipped, single branch).
5. From PREPARED:
   - `XA COMMIT xid` → commit and terminate.
   - `XA ROLLBACK xid` → roll back and terminate.

**Constraints:**
- XA support is limited to the InnoDB storage engine.
- Each XA transaction must have a unique xid (uniqueness assessed on gtrid+bqual). All branches of one global transaction share the same gtrid; bqual must differ per branch (a MySQL-specific limitation, not part of the XA spec).
- In the ACTIVE state, statements that cause an implicit commit (15.3.3) are rejected with `1399 (XAE07): XAER_RMFAIL: The command cannot be executed when global transaction is in the ACTIVE state`.
- Referencing an xid that does not correspond to an existing XA transaction errors (e.g. `ER_XAER_NOTA`).
- `XA RECOVER` requires the `XA_RECOVER_ADMIN` privilege (prevents discovery of other users' prepared xids). Output columns: `formatID`, `gtrid_length`, `bqual_length`, `data` (gtrid || bqual).
- MySQL 8.4 supports detached XA transactions (`xa_detach_on_prepare=ON`, default). After XA PREPARE the transaction detaches from the originating session and may be committed/rolled back by any connection. A later attempt by the original session to commit/roll back an already-terminated detached transaction fails with `ER_XAER_NOTA`. Detached XA transactions cannot use temporary tables.
- Two-phase binary logging: XA PREPARE writes the first part (with an initial GTID) using `XA_prepare_log_event`; XA COMMIT / XA ROLLBACK writes the second part (with a second GTID). The two parts may interleave with other XA transactions and may even land in different binlog files. A PREPARED XA transaction is persistent until explicitly committed or rolled back, making XA replication-safe.
- On a replica the prepared XA transaction is detached from the applier thread immediately after prepare and may be committed/rolled back by any thread. Use XA RECOVER (not Performance Schema transaction tables) to reliably identify transactions still in PREPARED state.
- Replication filters / binlog filters are unsupported with XA: filtering can produce empty XA transactions on a replica (unsupported) and corrupt internal state. `ER_XA_REPLICATION_FILTERS` is logged; empty filtered transactions stop the replica.
- XA transactions are unsafe for statement-based replication (`binlog_format=STATEMENT` issues a warning for DML inside XA; inverse-order prepare on a replica can deadlock). Use ROW or MIXED binlog format.
- XA START/BEGIN, XA END, XA COMMIT, XA ROLLBACK are not filtered by `--replicate-do-db` / `--replicate-ignore-db`.
- Known issue: reusing the same XID sequentially with a break during `XA COMMIT ... ONE PHASE` may desynchronize the binary log and the storage engine.

**Example:**
```sql
-- two-phase commit
XA START 'xatest';
INSERT INTO mytable (i) VALUES (10);
XA END 'xatest';
XA PREPARE 'xatest';
XA COMMIT 'xatest';

-- one-phase single-branch commit
XA START X'6162', X'6364', 7;
INSERT INTO mytable (i) VALUES (11);
XA END X'6162', X'6364', 7;
XA COMMIT X'6162', X'6364', 7 ONE PHASE;

-- recover prepared transactions
XA RECOVER CONVERT INTO;
```
