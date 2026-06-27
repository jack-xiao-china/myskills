# Maintenance Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-analyze.html

---

## ANALYZE

**Purpose**: Collect statistics about a database

### Synopsis
```sql
ANALYZE [ ( option [, ...] ) ] [ table_and_columns [, ...] ]

where option can be one of:
    VERBOSE [ boolean ]
    SKIP_LOCKED [ boolean ]
    BUFFER_USAGE_LIMIT size

and table_and_columns is:
    [ ONLY ] table_name [ * ] [ ( column_name [, ...] ) ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `VERBOSE` | Print progress messages (INFO level) |
| `SKIP_LOCKED` | Skip tables that cannot be locked immediately |
| `BUFFER_USAGE_LIMIT` | Buffer access strategy ring size (128 kB min, 16 GB max) |
| `ONLY` | Analyze only specified table, not children/partitions |
| `*` | Explicitly include children/partitions |
| `table_name` | Table to analyze (optional schema-qualified) |
| `column_name` | Specific columns to analyze |

### Key Notes
- Stores results in `pg_statistic` system catalog
- Query planner uses statistics for optimization
- Default: analyze all tables user has permission for
- Cannot analyze foreign tables unless FDW supports it
- Statistics are approximate (random sample)
- Uses `default_statistics_target` (default: 100)
- Per-column target: `ALTER TABLE ... SET STATISTICS`
- Requires `MAINTAIN` privilege or database ownership

---

## VACUUM

**Purpose**: Garbage-collect and optionally analyze a database

### Synopsis
```sql
VACUUM [ ( option [, ...] ) ] [ table_and_columns [, ...] ]

where option can be one of:
    FULL [ boolean ]
    FREEZE [ boolean ]
    VERBOSE [ boolean ]
    ANALYZE [ boolean ]
    DISABLE_PAGE_SKIPPING [ boolean ]
    SKIP_LOCKED [ boolean ]
    INDEX_CLEANUP { AUTO | ON | OFF }
    PROCESS_MAIN [ boolean ]
    PROCESS_TOAST [ boolean ]
    TRUNCATE [ boolean ]
    PARALLEL integer
    SKIP_DATABASE_STATS [ boolean ]
    ONLY_DATABASE_STATS [ boolean ]
    BUFFER_USAGE_LIMIT size

and table_and_columns is:
    [ ONLY ] table_name [ * ] [ ( column_name [, ...] ) ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `FULL` | Full vacuum: rewrite entire table, exclusive lock, slower |
| `FREEZE` | Aggressive freezing (equivalent to vacuum_freeze_min_age=0) |
| `VERBOSE` | Print progress messages (INFO level) |
| `ANALYZE` | Update statistics for planner |
| `DISABLE_PAGE_SKIPPING` | Disable all page-skipping behavior |
| `SKIP_LOCKED` | Skip tables that cannot be locked immediately |
| `INDEX_CLEANUP` | Index vacuuming: AUTO (default), ON, OFF |
| `PROCESS_MAIN` | Vacuum main relation (default: TRUE) |
| `PROCESS_TOAST` | Vacuum TOAST table (default: TRUE) |
| `TRUNCATE` | Truncate empty pages at end (default: TRUE unless vacuum_truncate=false) |
| `PARALLEL` | Parallel workers for index vacuum (cannot use with FULL) |
| `SKIP_DATABASE_STATS` | Skip updating database-wide statistics |
| `ONLY_DATABASE_STATS` | Only update database-wide statistics |
| `BUFFER_USAGE_LIMIT` | Buffer ring size (128 kB min, 16 GB max, cannot use with FULL alone) |

### VACUUM vs VACUUM FULL
| Feature | VACUUM | VACUUM FULL |
|---------|--------|-------------|
| Lock level | Share Update Exclusive | Access Exclusive |
| Concurrent writes | Allowed | Blocked |
| Space reclaimed | Available for re-use | Returned to OS |
| Speed | Faster | Much slower |
| Table rewrite | No | Yes |
| Parallel support | Yes (PARALLEL) | No |

### Key Constraints
- Cannot execute inside transaction block
- Requires `MAINTAIN` privilege or database ownership
- `PARALLEL`: limited by `max_parallel_maintenance_workers`
- `PARALLEL`: needs at least 2 indexes, index > `min_parallel_index_scan_size`
- GIN indexes: completes pending index insertions
- Changes `search_path` to `pg_catalog, pg_temp` during execution

---

## REINDEX

**Purpose**: Rebuild indexes

### Synopsis
```sql
REINDEX [ ( option [, ...] ) ] { INDEX | TABLE | SCHEMA } [ CONCURRENTLY ] name
REINDEX [ ( option [, ...] ) ] { DATABASE | SYSTEM } [ CONCURRENTLY ] [ name ]

where option can be one of:
    CONCURRENTLY [ boolean ]
    TABLESPACE new_tablespace
    VERBOSE [ boolean ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `INDEX` | Rebuild specified index |
| `TABLE` | Rebuild all indexes on table (includes TOAST) |
| `SCHEMA` | Rebuild all indexes in schema |
| `DATABASE` | Rebuild all indexes in database (except system catalogs) |
| `SYSTEM` | Rebuild system catalog indexes only |
| `name` | Target object name |
| `CONCURRENTLY` | Rebuild without locking writes |
| `TABLESPACE` | Move indexes to new tablespace |
| `VERBOSE` | Print progress messages |

### When to Use
- Index corrupted (software bugs, hardware failures)
- Index bloated (many empty/near-empty pages)
- Changed storage parameter (fillfactor) needs full effect
- Recover invalid index from failed CONCURRENTLY build

### Key Constraints
- INDEX/TABLE on partitioned objects: cannot be in transaction block
- SCHEMA/DATABASE/SYSTEM: cannot be in transaction block
- SYSTEM: does not support CONCURRENTLY
- Exclusion constraint indexes: cannot be reindexed concurrently
- Requires `MAINTAIN` privilege on table (INDEX/TABLE)
- Requires ownership or `pg_maintain` for SCHEMA/DATABASE
- `search_path` changed to `pg_catalog, pg_temp` during execution

---

## CLUSTER

**Purpose**: Cluster a table according to an index

### Synopsis
```sql
CLUSTER [ VERBOSE ] table_name [ USING index_name ]
CLUSTER [ VERBOSE ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `VERBOSE` | Print progress messages |
| `table_name` | Table to cluster |
| `index_name` | Index to cluster by (optional if previously clustered) |

### Key Notes
- Physically reorders table by index key
- One-time operation: future inserts/updates not ordered
- Requires `ACCESS EXCLUSIVE` lock
- Equivalent to VACUUM FULL + ordering
- All indexes rebuilt during CLUSTER
- `CLUSTER` alone reclusters all previously clustered tables
- Cannot execute inside transaction block
- Requires `MAINTAIN` privilege or table ownership

---

## CHECKPOINT

**Purpose**: Force a transaction checkpoint

### Synopsis
```sql
CHECKPOINT
```

### Key Notes
- Forces all dirty buffers to disk
- Superuser only
- Normally automatic (at intervals, shutdown, etc.)
- May cause I/O spike

---

## LOCK

**Purpose**: Lock a table

### Synopsis
```sql
LOCK [ TABLE ] [ ONLY ] name [ * ] [, ...] [ IN lockmode MODE ] [ NOWAIT ]

where lockmode is one of:
    ACCESS SHARE | ROW SHARE | ROW EXCLUSIVE | SHARE UPDATE EXCLUSIVE
    | SHARE | SHARE ROW EXCLUSIVE | EXCLUSIVE | ACCESS EXCLUSIVE
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `TABLE` | Optional keyword |
| `ONLY` | Lock only the named table, not its children/partitions |
| `name` | Name (optionally schema-qualified) of an existing table to lock |
| `*` | Explicitly include descendant tables (default when `ONLY` is omitted) |
| `lockmode` | Lock mode (see table below); defaults to `ACCESS EXCLUSIVE` if omitted |
| `NOWAIT` | Abort the transaction with an error if the lock cannot be acquired immediately |

### Lock Modes
| Mode | Typical Auto-Acquire | Conflicts With |
|------|----------------------|----------------|
| `ACCESS SHARE` | `SELECT` | `ACCESS EXCLUSIVE` |
| `ROW SHARE` | `SELECT FOR UPDATE/SHARE` | `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `ROW EXCLUSIVE` | `INSERT`/`UPDATE`/`DELETE` | `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE UPDATE EXCLUSIVE` | `VACUUM` (non-FULL), `ANALYZE` | `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE` | `CREATE INDEX` | `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE ROW EXCLUSIVE` | — (not auto-acquired) | `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `EXCLUSIVE` | — (not auto-acquired) | `ROW SHARE`, `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `ACCESS EXCLUSIVE` | `ALTER TABLE`, `DROP TABLE`, `TRUNCATE`, `VACUUM FULL`, `CLUSTER` | All modes |

### Key Constraints
- Obtains a **table-level lock**; once acquired, the lock is held for the remainder of the current transaction. There is no `UNLOCK TABLE` — locks are always released at transaction end
- `LOCK TABLE` is **useless outside a transaction block** (the lock would be released at statement end); PostgreSQL raises an error if `LOCK` is used outside a transaction block. Use `BEGIN`/`COMMIT` (or `ROLLBACK`) to define a transaction block
- PostgreSQL automatically acquires the **least restrictive** lock mode possible for commands that reference tables. `LOCK TABLE` is only for cases requiring more restrictive locking than the default
- If no `lockmode` is specified, **`ACCESS EXCLUSIVE`** (the most restrictive mode) is used — specify the mode explicitly to avoid blocking all concurrent access unnecessarily
- `NOWAIT`: if the specified lock(s) cannot be acquired immediately without waiting, the transaction is aborted (contrasts with the default behavior of waiting for conflicting locks to release)
- Locking a view recursively locks all relations appearing in the view definition query with the same lock mode
- Privilege rules for the lockmode: `MAINTAIN`/`UPDATE`/`DELETE`/`TRUNCATE` → any mode permitted; `INSERT` → `ROW EXCLUSIVE` (or a less-conflicting mode); `SELECT` → `ACCESS SHARE` only. For `security_invoker` views, the user performing the lock (not the view owner) must hold the relevant privileges on the underlying base relations
- **Avoid `LOCK` in ordinary application code** — normal DML acquires the correct locks automatically within the transaction. Reserve `LOCK TABLE` for explicit concurrency-control patterns (e.g., ensuring a stable snapshot for the duration of the transaction at `READ COMMITTED`, or serializing a class of transactions via `SHARE ROW EXCLUSIVE`)
- **Deadlock avoidance**: acquire locks on the same objects in the same order across transactions; when multiple lock modes are involved for a single object, acquire the most restrictive mode first. Classic pitfall: two transactions each take `SHARE` then try to acquire `ROW EXCLUSIVE` to update → deadlock (a transaction's own locks never conflict, but the other transaction's `SHARE` blocks the `ROW EXCLUSIVE`)
- The `ROW`-prefixed mode names are misnomers for `LOCK TABLE` (it deals only with table-level locks); they indicate the user's intention to acquire row-level locks within the locked table and differ only in which modes conflict with which
- No `LOCK TABLE` in the SQL standard (which uses `SET TRANSACTION` to specify concurrency levels). Compatible with Oracle except for `ACCESS SHARE`, `ACCESS EXCLUSIVE`, and `SHARE UPDATE EXCLUSIVE` lock modes
- See `testing/domains/mvcc-concurrency.md` for the full lock-mode conflict matrix and the MVCC / deadlock test factor model

---

## Examples

### ANALYZE Examples
```sql
-- Analyze entire database
ANALYZE;

-- Analyze specific table
ANALYZE my_table;

-- Analyze specific columns
ANALYZE my_table (col1, col2);

-- Analyze with verbose output
ANALYZE (VERBOSE) my_table;

-- Analyze with buffer limit
ANALYZE (BUFFER_USAGE_LIMIT '256MB') large_table;
```

### VACUUM Examples
```sql
-- Standard vacuum
VACUUM my_table;

-- Vacuum and analyze
VACUUM (ANALYZE) my_table;

-- Full vacuum
VACUUM (FULL) my_table;

-- Freeze tuples
VACUUM (FREEZE) my_table;

-- Parallel vacuum with verbose
VACUUM (VERBOSE, PARALLEL 4) large_table;

-- Vacuum with buffer limit
VACUUM (BUFFER_USAGE_LIMIT '1GB') large_table;

-- Skip locked tables
VACUUM (SKIP_LOCKED) my_table;

-- Vacuum without index cleanup
VACUUM (INDEX_CLEANUP OFF) my_table;
```

### REINDEX Examples
```sql
-- Rebuild single index
REINDEX INDEX my_index;

-- Rebuild all indexes on table
REINDEX TABLE my_table;

-- Rebuild concurrently
REINDEX TABLE CONCURRENTLY my_table;

-- Rebuild to new tablespace
REINDEX (TABLESPACE fast_space) INDEX my_index;

-- Rebuild entire database
REINDEX DATABASE my_database;
```

### CLUSTER Examples
```sql
-- Cluster table by index
CLUSTER employees USING idx_employee_name;

-- Recluster previously clustered table
CLUSTER employees;

-- Recluster all previously clustered tables
CLUSTER;
```

### LOCK Examples
```sql
-- Obtain SHARE lock on a primary-key table before inserting into a foreign-key table
BEGIN WORK;
LOCK TABLE films IN SHARE MODE;
SELECT id FROM films
    WHERE name = 'Star Wars: Episode I - The Phantom Menace';
-- Do ROLLBACK if record was not returned
INSERT INTO films_user_comments VALUES (_id_, 'GREAT! I was waiting for it for so long!');
COMMIT WORK;

-- SHARE ROW EXCLUSIVE lock on a primary-key table before a delete operation
BEGIN WORK;
LOCK TABLE films IN SHARE ROW EXCLUSIVE MODE;
DELETE FROM films_user_comments WHERE id IN
    (SELECT id FROM films WHERE rating < 5);
DELETE FROM films WHERE rating < 5;
COMMIT WORK;

-- Do not wait if the lock cannot be acquired immediately
LOCK TABLE my_table IN SHARE MODE NOWAIT;
```

---

## Key Limits and Constraints Summary

| Command | Key Constraint |
|---------|----------------|
| ANALYZE | Requires MAINTAIN privilege or DB ownership |
| VACUUM | Cannot run in transaction block |
| VACUUM FULL | Access Exclusive lock, no PARALLEL |
| VACUUM PARALLEL | Max limited by max_parallel_maintenance_workers |
| REINDEX | Cannot run in transaction block (SCHEMA/DB/SYSTEM) |
| REINDEX SYSTEM | No CONCURRENTLY support |
| CLUSTER | Access Exclusive lock, cannot run in transaction block |
| CHECKPOINT | Superuser only |
| LOCK | Useless outside a transaction block; default mode is ACCESS EXCLUSIVE |

### Buffer Limits
| Parameter | Min | Max |
|-----------|-----|-----|
| BUFFER_USAGE_LIMIT | 128 kB | 16 GB |

---

## Autovacuum Notes

- `autovacuum` daemon handles routine maintenance
- Tracks table modifications via statistics collector
- Triggers when:
  - Dead tuples > `autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor * reltuples`
  - Modified tuples > `autovacuum_analyze_threshold + autovacuum_analyze_scale_factor * reltuples`
- Can be disabled per-table: `ALTER TABLE SET (autovacuum_enabled = off)`
- Manual VACUUM/ANALYZE recommended when autovacuum disabled

---

## See Also

- table-definition.md (for storage parameters)
- transaction-control.md (for transaction handling)
- testing/domains/mvcc-concurrency.md (for lock-mode conflict matrix and MVCC/deadlock test factors)