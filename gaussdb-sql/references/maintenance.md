---
name: gaussdb-maintenance
description: GaussDB/openGauss maintenance statements reference (ANALYZE, VACUUM, REINDEX, CLUSTER, CHECKPOINT, COMMENT, LOCK TABLE, SET/RESET session parameters)
type: reference
---

# GaussDB Maintenance Syntax Reference

Source: GaussDB SQL Reference Guide V2.0-8.x, sections 7.12.7.44 (ANALYZE), 7.12.9.2 (CHECKPOINT), 7.12.9.5 (CLUSTER), 7.12.9.6 (COMMENT), 7.12.15.2 (LOCK), 7.12.18.4 (REINDEX), 7.12.18.8 (RESET), 7.12.19.10–7.12.19.12 (SET), 7.12.22.1 (VACUUM).

## GaussDB-Specific Maintenance Notes (read first)

- **Privilege model**: maintenance on a table requires ownership or `VACUUM`/`ANALYZE` privilege; when `disable_privilege_escalation` is off the system administrator has all such privileges. Database-wide `ANALYZE`/`VACUUM` skips tables the running user cannot access.
- **`xc_maintenance_mode`**: distributed maintenance statements (e.g. `CLUSTER`/`VACUUM FULL` on the system catalog, or running them across the distributed system) require the GUC `xc_maintenance_mode = on`; otherwise they target only the local node.
- **Storage engines**: astore (heap with history versions, needs `VACUUM`) vs ustore (undo-based; `AUTOVACUUM` also vacuums undo). `VACUUM FULL` semantics differ by storage engine.
- **Locking**: `CLUSTER` and `VACUUM FULL` take `ACCESS EXCLUSIVE` locks; run during maintenance windows or use `ONLINE` for `VACUUM FULL`.
- **DDL implicit commit**: in GaussDB, DDL statements (including `COMMENT`) are auto-committed in many compatibility modes — do not assume they participate in a surrounding transaction block.

## ANALYZE | ANALYSE

```sql
-- Collect table/column statistics
{ ANALYZE | ANALYSE } [ VERBOSE ]
    [ table_name [ ( column_name [, ...] ) ] ] [ WITH PARTITION_MODE ];

-- Collect partition-level statistics
{ ANALYZE | ANALYSE } [ VERBOSE ]
    table_name [ ( column_name [, ...] ) ]
    { SUBPARTITION | PARTITION } ( partition_name );

-- Multi-column (extended) statistics
{ ANALYZE | ANALYSE } [ VERBOSE ]
    table_name (( column_1_name, column_2_name [, ...] )) [ WITH partition_mode ];

-- Verify data files
{ ANALYZE | ANALYSE } VERIFY { FAST | COMPLETE };
{ ANALYZE | ANALYSE } VERIFY { FAST | COMPLETE } { table_name | index_name } [ CASCADE ];
{ ANALYZE | ANALYSE } VERIFY { FAST | COMPLETE } table_name PARTITION ( partition_name ) [ CASCADE ];
```

**Parameters:**
- `VERBOSE` — print progress info.
- `table_name` — target table (may be schema-qualified); currently does not support writeable tables for collection.
- `column_name` — target columns; default all.
- `PARTITION_MODE` — partitioned-table collection granularity: `ALL`, `GLOBAL`, `PARTITION`, `GLOBAL AND PARTITION`, `SUBPARTITION`, `ALL COMPLETE`, `AUTO` (default, governed by `statistic_granularity`/`default_statistic_granularity`).
- `FAST | COMPLETE` — verification depth: `FAST` checks page header/CRC; `COMPLETE` also verifies pointers and tuple internals.
- `CASCADE` — verify dependent indexes too.

**Constraints:**
- Cannot run inside a transaction block, a function, or a stored procedure.
- `ANALYZE VERIFY` does not affect remote foreign tables; on critical page corruption the DB may refuse further checks.
- Extended statistics: with `enable_functional_dependency` off, max 4 columns per stat; with it on, max 32.
- Database-wide `ANALYZE` (no table) only collects for tables the current user owns/has privilege on.

**Example:**
```sql
ANALYZE customer_info;
ANALYZE VERBOSE customer_info(wr_returned_time_sk);
ANALYZE VERBOSE customer_par PARTITION(P1);
ANALYZE VERIFY FAST customer_info;
ANALYZE VERIFY FAST customer_index;
ANALYZE VERIFY COMPLETE customer_par PARTITION (P1) CASCADE;
```

## VACUUM

```sql
-- Option-list form (keyword order matters here)
VACUUM [ ( { FULL | FREEZE | VERBOSE | { ANALYZE | ANALYSE } } [, ... ] ) ]
    [ table_name [ ( column_name [, ...] ) ]
      [ PARTITION ( partition_name ) | SUBPARTITION ( subpartition_name ) ] ]
    [ OFFLINE | [ ONLINE [ WITH ( { online_parameter = value } [, ...] ) ] ] ];

-- Plain form (no statistics)
VACUUM [ FULL ] [ FREEZE ] [ VERBOSE ]
    [ table_name [ PARTITION ( partition_name ) | SUBPARTITION ( subpartition_name ) ] ]
    [ OFFLINE | [ ONLINE [ WITH ( { online_parameter = value } [, ...] ) ] ] ];

-- Vacuum + collect statistics (keyword order matters)
VACUUM [ FULL ] [ FREEZE ] [ VERBOSE ] { ANALYZE | ANALYSE } [ VERBOSE ]
    [ table_name [ ( column_name [, ...] ) ] ] [ PARTITION ( partition_name ) ]
    [ OFFLINE | [ ONLINE [ WITH ( { online_parameter = value } [, ...] ) ] ] ];

-- Bucket-level (freezes pg_hashbucket bucketxid; statistics not collected in current version)
VACUUM FREEZE BUCKETS ( bucketid [, ...] );
```

**Parameters:**
- `FULL` — reclaim space by rewriting the table; requires extra disk space (~table size); can only run one `VACUUM FULL` at a time per table.
- `FREEZE` — equivalent to setting `vacuum_freeze_min_age = 0` for this run.
- `VERBOSE` — print detailed per-table progress.
- `ANALYZE | ANALYSE` — also collect statistics for the optimizer.
- `table_name` — target table; default all tables in the current database.
- `column_name` — specific columns (only with `ANALYZE`).
- `PARTITION ( partition_name )` / `SUBPARTITION ( subpartition_name )` — limit to one (sub)partition.
- `ONLINE | OFFLINE` — `ONLINE` runs concurrently so DML is not long-blocked; `OFFLINE` (default) is the offline form. `ONLINE` is only valid with `VACUUM FULL`.
- `online_parameter` (only with `ONLINE`): `parallel_threads` (1–32, default 1), `max_catchup_times` (1–50, default 50).

**Constraints (GaussDB-specific):**
- Cannot run inside a transaction block.
- `VACUUM FULL` cannot run concurrently with other `VACUUM FULL` on the same table; takes `ACCESS EXCLUSIVE`.
- `VACUUM FULL` does **not** support: cross-database-level vacuum, partitioned tables (use partition-level), non-paged tables, hash-bucket tables, unlogged tables, or HTAP tables. `ONLINE`/`FREEZE` is not combinable with `VACUUM FULL` for unsupported types (degrades to OFFLINE with a NOTICE).
- `VACUUM FULL` is not supported in M-Compatibility mode.
- After `DELETE`, a subsequent `VACUUM FULL` may not reclaim space immediately — run ~1000 `SELECT`s, wait 1s, or run one transaction before `VACUUM FULL`.
- Running `VACUUM FULL` switches the session into a schema named `online$$ddl$$[hash]` for the duration; do not query user tables from that schema, and `gs_dump` skips it by default.
- If `VACUUM FULL` fails, call `online_ddl_cleanup()` to clean up residual temp schemas/tables.
- ustore: `AUTOVACUUM` also vacuums undo; astore: `VACUUM` reclaims dead tuples.
- `xc_maintenance_mode = on` is required to run `VACUUM FULL` against the distributed system catalog.

**Example:**
```sql
VACUUM ANALYZE tbl_test;

-- Reclaim space after large delete
CREATE TABLE tbl_test2(c1 int);
INSERT INTO tbl_test2 VALUES (generate_series(1,100000));
DELETE FROM tbl_test2;
VACUUM FULL ANALYZE tbl_test2;

-- Online vacuum with parallel threads
VACUUM FULL ONLINE WITH (parallel_threads = 4, max_catchup_times = 20) tbl_test2;
```

## REINDEX

```sql
-- Rebuild a normal index / table / database / system
REINDEX { INDEX | [INTERNAL] TABLE | DATABASE | SYSTEM } [ CONCURRENTLY ] name [ FORCE ];

-- Rebuild a cross-bucket index with options
REINDEX [ ( option [, ...] ) ] { INDEX } [ CONCURRENTLY ] name [ FORCE ];

-- Rebuild a partitioned index/table partition
REINDEX { INDEX | [INTERNAL] TABLE } name
    PARTITION partition_name [ FORCE ];
```

**Parameters:**
- `INDEX` — rebuild the named index.
- `TABLE` — rebuild all indexes of the named table (including TOAST indexes); `[INTERNAL] TABLE` rebuilds internal/DFS-table indexes.
- `DATABASE` — rebuild all indexes of the current database (excluding TOAST when `CONCURRENTLY`).
- `SYSTEM` — rebuild system-catalog indexes only (not user indexes) of the current database.
- `option` — currently only `CROSSBUCKET` (`ON`/`OFF`): whether to convert a hash-bucket index between CBI and LBI forms.
- `CONCURRENTLY` — rebuild without blocking DML (takes `ShareUpdateExclusiveLock`); only B-tree / UB-tree; only normal, GLOBAL, and LOCAL indexes (not GSI, not PCR ubtree).
- `name` — index/table/database name (schema-qualified allowed).
- `FORCE` — forcibly rebuild even if the index appears valid.
- `partition_name` — partition of a partitioned index/table.

**Constraints:**
- `REINDEX DATABASE`/`SYSTEM` are non-concurrent rebuilds and cannot run inside a transaction block.
- `REINDEX CONCURRENTLY` may fail leaving an invalid index named `*_ccnew` — drop it manually with `DROP INDEX` (or `DROP TABLE`).
- Concurrent rebuild creates up to 4 backend sessions (similar to `CREATE INDEX CONCURRENTLY`); failures may require manual cleanup of temp indexes (suffix `_ccnew{n}`).
- Rebuilt index type must match the original index type.
- Materialized views cannot be reindexed.
- With `lpi_parallel_method = PARTITION` and `parallel_workers > 0`, partitioned-index parallel rebuild is supported.

**Example:**
```sql
REINDEX INDEX idx_test_c1;
REINDEX INDEX CONCURRENTLY idx_test_c1;
REINDEX TABLE tbl_test;
REINDEX TABLE CONCURRENTLY tbl_test;
REINDEX INDEX idx_part PARTITION p1;
```

## CLUSTER

```sql
-- Cluster one table
CLUSTER [ VERBOSE ] table_name [ USING index_name ];

-- Cluster one partition of a partitioned table
CLUSTER [ VERBOSE ] table_name PARTITION ( partition_name ) [ USING index_name ];

-- Re-cluster all previously-clustered tables
CLUSTER [ VERBOSE ];
```

**Parameters:**
- `VERBOSE` — print progress.
- `table_name` — target table.
- `USING index_name` — the B-tree index to cluster on. On the first cluster of a table the index must be specified; later clusters may omit it to reuse the recorded clustered index.
- `partition_name` — partition of a partitioned table.

**Constraints:**
- Only B-tree indexes support `CLUSTER`.
- `CLUSTER` takes an `ACCESS EXCLUSIVE` lock — no other access (read or write) is allowed during clustering.
- Requires free disk space ≥ table size (the table is rewritten).
- Subsequent inserts/updates are **not** physically re-clustered; only the rows at cluster time are reordered.
- Use `ALTER TABLE ... CLUSTER ON index_name` to record the cluster index for future implicit clustering; `ALTER TABLE ... SET WITHOUT CLUSTER` removes it.
- Cannot run inside a transaction block.
- `xc_maintenance_mode = on` is required to `CLUSTER` the system catalog.
- Run `ANALYZE` after `CLUSTER` so the optimizer has up-to-date stats.

**Example:**
```sql
CREATE TABLE test_c1(id int, name varchar(20));
CREATE INDEX idx_test_c1_id ON test_c1(id);
INSERT INTO test_c1 VALUES (3,'Joe'),(1,'Jack'),(2,'Scott');
CLUSTER test_c1 USING idx_test_c1_id;
SELECT * FROM test_c1;          -- ordered by id: 1,2,3

-- Partition-level
CLUSTER test_c2 PARTITION (p2) USING idx_test_c2_id1;

-- Re-cluster all previously clustered tables
CLUSTER VERBOSE;
```

## CHECKPOINT

```sql
CHECKPOINT;
```

**Parameters:** none.

**Constraints:**
- Only a system administrator or maintenance administrator may execute `CHECKPOINT`.
- Forces an immediate checkpoint (not waiting for the next WAL timeout).
- Not supported inside a PDB.
- Governed by `checkpoint_segments`, `checkpoint_timeout`, `incremental_checkpoint_timeout`.

**Example:**
```sql
CHECKPOINT;
```

## COMMENT

```sql
COMMENT ON
{
    AGGREGATE agg_name ( agg_type [, ...] ) |
    CAST (source_type AS target_type) |
    COLLATION object_name |
    COLUMN { table_name.column_name | view_name.column_name } |
    CONSTRAINT constraint_name ON table_name |
    CONVERSION object_name |
    DATABASE object_name |
    DOMAIN object_name |
    EXTENSION object_name |
    FOREIGN DATA WRAPPER object_name |
    FOREIGN TABLE object_name |
    FUNCTION function_name ( [ {[ argname ] [ argmode ] argtype} [, ...] ] ) |
    INDEX object_name |
    OPERATOR operator_name (left_type, right_type) |
    OPERATOR CLASS object_name USING index_method |
    OPERATOR FAMILY object_name USING index_method |
    [ PROCEDURAL ] LANGUAGE object_name |
    ROLE object_name |
    RULE rule_name ON table_name |
    SCHEMA object_name |
    SERVER object_name |
    TABLE object_name |
    TABLESPACE object_name |
    TEXT SEARCH CONFIGURATION object_name |
    TEXT SEARCH DICTIONARY object_name |
    TEXT SEARCH PARSER object_name |
    TEXT SEARCH TEMPLATE object_name |
    TYPE object_name |
    VIEW object_name |
    TRIGGER trigger_name ON table_name
}
IS 'text';
```

**Parameters:**
- `object_name` — name of the target object (schema-qualifiable).
- `table_name.column_name` / `view_name.column_name` — column reference.
- `constraint_name` / `rule_name` / `trigger_name` — name of the sub-object on `table_name`.
- `agg_name` / `function_name` / `operator_name` — routine/operator name with signatures.
- `source_type` / `target_type` — cast types.
- `text` — the comment text; `NULL` deletes the comment.

**Constraints:**
- Each object stores one comment; re-issuing `COMMENT` replaces it. Drop a comment by setting `IS NULL`.
- Dropping the object automatically drops its comment.
- Only the object owner or a user with `COMMENT` privilege may comment; system administrator has all privileges.
- `COMMENT ON ROLE` for system admin/system-admin roles requires the system administrator; roles with `CREATE ROLE` may also comment on system-admin roles.
- Comments on cluster-level objects (database, role, tablespace) are stored globally and visible to any user on any database.
- Not supported inside a PDB for `COMMENT ON DATABASE`.

**Example:**
```sql
CREATE TABLE emp(empno varchar(7), ename varchar(50), job varchar(50), mgr varchar(7), deptno int);
COMMENT ON TABLE emp IS 'Employee table';
COMMENT ON COLUMN emp.empno IS 'Employee number';
COMMENT ON COLUMN emp.ename IS 'Employee name';
-- Remove a comment
COMMENT ON TABLE emp IS NULL;
```

## LOCK | LOCK TABLE

```sql
LOCK [ TABLE ] {[ ONLY ] name [, ...] | {name [ * ]} [, ...]}
    [ IN { ACCESS SHARE
         | ROW SHARE
         | ROW EXCLUSIVE
         | SHARE UPDATE EXCLUSIVE
         | SHARE
         | SHARE ROW EXCLUSIVE
         | EXCLUSIVE
         | ACCESS EXCLUSIVE } MODE ]
    [ NOWAIT ];
```

**The 8 lock modes** (weakest → strongest):

| Mode | Used by | Conflicts with |
|------|---------|----------------|
| `ACCESS SHARE` | `SELECT` | `ACCESS EXCLUSIVE` |
| `ROW SHARE` | `SELECT FOR UPDATE/SHARE` | `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `ROW EXCLUSIVE` | `INSERT`/`UPDATE`/`DELETE` | `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE UPDATE EXCLUSIVE` | `VACUUM` (non-FULL), `ANALYZE`, `CREATE INDEX CONCURRENTLY` | `SHARE UPDATE EXCLUSIVE`, `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE` | `CREATE INDEX` (non-CONCURRENTLY) | `ROW EXCLUSIVE`, `SHARE UPDATE EXCLUSIVE`, `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE ROW EXCLUSIVE` | (manual) | all except `ACCESS SHARE` |
| `EXCLUSIVE` | (manual) | all except `ACCESS SHARE` |
| `ACCESS EXCLUSIVE` | `ALTER TABLE`, `DROP TABLE`, `TRUNCATE`, `REINDEX`, `CLUSTER`, `VACUUM FULL` | all modes |

**Parameters:**
- `name` — table name (schema-qualifiable). `*` includes inheritance children.
- `ONLY` — lock only the named table, not its children.
- `MODE` — one of the 8 lock modes above; default `ACCESS EXCLUSIVE`.
- `NOWAIT` — error out immediately if the lock cannot be acquired, instead of waiting.

**Constraints:**
- `LOCK TABLE` only acquires table-level locks; row-level locks come from `SELECT ... FOR UPDATE`.
- Locks are released at transaction end (commit/rollback). Issuing `LOCK TABLE` outside a transaction block raises an error.
- There is no `UNLOCK TABLE`.
- `LOCK TABLE ... IN ACCESS SHARE MODE` requires `SELECT`; explicit lock modes that block writes require `UPDATE`/`DELETE`.
- Without `xc_maintenance_mode`, distributed `LOCK` against the system catalog uses `ACCESS EXCLUSIVE`.
- Business applications should generally prefer `SELECT ... FOR UPDATE` over `LOCK TABLE`.

**Example:**
```sql
START TRANSACTION;
LOCK TABLE tpcds.reason_t1 IN SHARE ROW EXCLUSIVE MODE;
DELETE FROM tpcds.reason_t1 WHERE r_reason_sk = 7;
COMMIT;

-- NOWAIT
START TRANSACTION;
LOCK TABLE tpcds.reason_t1 IN ACCESS EXCLUSIVE MODE NOWAIT;
COMMIT;
```

## SET (Session Parameters)

```sql
-- Set a run-time parameter
SET [ SESSION | LOCAL ]
    { config_parameter { { TO | = } { value | DEFAULT } | FROM CURRENT } };

-- Set the current schema
SET [ SESSION | LOCAL ]
    { CURRENT_SCHEMA { TO | = } { schema | DEFAULT }
    | SCHEMA 'schema' };

-- Set the time zone
SET [ SESSION | LOCAL ] TIME ZONE { timezone | LOCAL | DEFAULT };

-- Set client encoding (B-mode)
SET [ SESSION | LOCAL ] NAMES { 'charset_name' [ COLLATE 'collation_name' ] | DEFAULT };

-- B-mode assignment
SET [ SESSION | @@SESSION. | @@ ] { config_parameter = { expr | DEFAULT } };

-- Set a user variable (B-mode)
SET @var_name := expr [, @var_name := expr] ...;

-- Set XML option
SET [ SESSION | LOCAL ] XML OPTION { DOCUMENT | CONTENT };
```

**Parameters:**
- `SESSION` (default) — applies to the current session. Without `SESSION`/`LOCAL`, defaults to `SESSION`. Outside a transaction the effect persists for the session; inside a transaction the effect is lost after rollback (committed effects persist).
- `LOCAL` — current transaction only; discarded after `COMMIT`/`ROLLBACK`. A later `SET` (without `LOCAL`) overrides a prior `SET LOCAL` within the same transaction.
- `config_parameter` — run-time parameter name (see `SHOW ALL`).
- `value` — the value to set.
- `DEFAULT` — reset to the default value.
- `FROM CURRENT` — set to the current value (used for `ALTER ... SET ... FROM CURRENT`).
- `TIME ZONE timezone` — set `TimeZone`; `DEFAULT` is `PRC`.

**Constraints:**
- `SET LOCAL` inside a transaction block is reset on `COMMIT`/`ROLLBACK`.
- B-mode (`sql_compatibility = 'B'`) supports `@@SESSION.`/`@@` prefixes and user variables (`@var_name`).
- Parameters take effect immediately for the current session (or transaction for `LOCAL`).

**Example:**
```sql
SET timezone TO 'Europe/Rome';
SHOW timezone;            -- Europe/Rome
SET timezone TO DEFAULT;
SHOW timezone;            -- PRC

SET extra_float_digits = 2;
SET DateStyle = 'ISO';
SET CURRENT_SCHEMA = myschema;
SET enable_fast_query_shipping = off;
```

## RESET

```sql
RESET { configuration_parameter | CURRENT_SCHEMA | TIME ZONE
      | TRANSACTION ISOLATION LEVEL | SESSION AUTHORIZATION | ALL };
```

**Parameters:**
- `configuration_parameter` — run-time parameter name (see `SHOW ALL`).
- `CURRENT_SCHEMA` — current schema.
- `TIME ZONE` — time zone.
- `TRANSACTION ISOLATION LEVEL` — transaction isolation level.
- `SESSION AUTHORIZATION` — current session user identity.
- `ALL` — all run-time parameters.

**Constraints:**
- `RESET` is functionally `SET configuration_parameter TO DEFAULT`; effects are rolled back on transaction rollback.
- `RESET ALL` resets all settable run-time parameters to their defaults (from `gaussdb.conf`).

**Example:**
```sql
SET timezone TO 'Europe/Rome';
RESET timezone;
SHOW timezone;            -- PRC

RESET ALL;
```

## Common Validation Issues

| Issue | Example | Fix |
|-------|---------|-----|
| Running maintenance in a txn block | `BEGIN; VACUUM; COMMIT;` | `VACUUM`/`ANALYZE`/`REINDEX DATABASE`/`CLUSTER` cannot run in a transaction — run them standalone |
| `LOCK TABLE` outside a transaction | `LOCK TABLE t;` (no `BEGIN`) | Wrap in `BEGIN ... COMMIT` |
| `VACUUM FULL` right after `DELETE` | `DELETE; VACUUM FULL t;` | Wait, run ~1000 `SELECT`s, or one extra txn before `VACUUM FULL` |
| `CLUSTER` without an index on first run | `CLUSTER test;` | Specify `USING index_name` on the first cluster of a table |
| `REINDEX CONCURRENTLY` leaves `_ccnew` index | invalid index after failure | `DROP INDEX` the residual `*_ccnew` index (or `DROP TABLE`) |
| `CHECKPOINT` by non-sysadmin | ordinary user runs `CHECKPOINT` | Connect as sysadmin/maintenance admin |
| M-Compatibility `VACUUM FULL` | `VACUUM FULL` in M-mode DB | Not supported — switch DB mode or use plain `VACUUM` |

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\gaussdb-sql-guide-2026.md` — sections 7.12.7.44 (ANALYZE), 7.12.9.2 (CHECKPOINT), 7.12.9.5 (CLUSTER), 7.12.9.6 (COMMENT), 7.12.15.2 (LOCK), 7.12.18.4 (REINDEX), 7.12.18.8 (RESET), 7.12.19.10–7.12.19.12 (SET/SHOW), 7.12.22.1 (VACUUM).
