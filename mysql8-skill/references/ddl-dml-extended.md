---
name: ddl-dml-extended
description: MySQL 8.4 Extended DDL and DML Statements - statements beyond the core ddl-dml.md coverage (Chapter 15.1/15.2)
type: reference
---

# MySQL 8.4 Extended DDL and DML Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.1, 15.2

This file covers DDL/DML statements not already documented in `ddl-dml.md`.
Statements already covered there (CREATE DATABASE/TABLE/INDEX/VIEW, ALTER TABLE,
DROP DATABASE/TABLE/INDEX/VIEW, TRUNCATE TABLE, SELECT, INSERT, UPDATE, DELETE,
REPLACE, WITH CTE) are cross-referenced rather than duplicated. Stored-object
creation statements fully documented in `stored-objects.md` (CREATE PROCEDURE,
CREATE FUNCTION stored, CREATE TRIGGER, CREATE EVENT, CALL) are also
cross-referenced; only their DDL-surface variants/alter counterparts appear here.

## Table of Contents
- [15.1 Data Definition Statements (Extended)](#15-1-data-definition-statements-extended)
- [15.2 Data Manipulation Statements (Extended)](#15-2-data-manipulation-statements-extended)

---

## 15.1 Data Definition Statements (Extended)

### ALTER DATABASE

```sql
ALTER {DATABASE | SCHEMA} [db_name]
    alter_option [, alter_option] ...

alter_option: {
    [DEFAULT] CHARACTER SET [=] charset_name
  | [DEFAULT] COLLATE [=] collation_name
  | [DEFAULT] ENCRYPTION [=] {'Y' | 'N'}
  | READ ONLY [=] {DEFAULT | 0 | 1}
}
```

**Purpose:** Change overall characteristics of a database (stored in the data
dictionary). `ALTER SCHEMA` is a synonym. If `db_name` is omitted, applies to the
default database.

**Key options:**
- `CHARACTER SET` / `COLLATE`: change default database character set/collation.
  Changing one may implicitly change the other. Stored routines that used the
  database defaults must be dropped and recreated to pick up new defaults.
- `ENCRYPTION {'Y'|'N'}`: default database encryption, inherited by *newly
  created* tables only. Existing tables keep their encryption. The `mysql`
  system schema cannot be set to default encryption. If
  `table_encryption_privilege_check` is enabled, `TABLE_ENCRYPTION_ADMIN` is
  required to deviate from `default_table_encryption`.
- `READ ONLY = {0|1|DEFAULT}`: controls whether the database and its objects
  may be modified. Useful for database migration. Permitted in `ALTER DATABASE`
  but **not** in `CREATE DATABASE`. Cannot be enabled for `mysql`,
  `information_schema`, `performance_schema`. Displayed by
  `SHOW CREATE DATABASE` inside a comment (`/* READ ONLY = 1 */`) which the
  server ignores on restore — so mysqldump restores a read-only database as
  writable; you must re-apply `ALTER DATABASE ... READ ONLY=1` manually.

**Privilege:** `ALTER` on the database.

**Concurrency:** Blocks until all concurrent transactions that have accessed an
object in the database have committed; conversely, write transactions block
until the `ALTER DATABASE` commits.

**Example:**
```sql
ALTER DATABASE mydb
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_ai_ci
    ENCRYPTION='Y';

-- Make read-only for migration (suppress binary log to spare replicas)
SET sql_log_bin = OFF;
ALTER DATABASE mydb READ ONLY = 1;
```

---

### ALTER EVENT

```sql
ALTER
    [DEFINER = user]
    EVENT event_name
    [ON SCHEDULE schedule]
    [ON COMPLETION [NOT] PRESERVE]
    [RENAME TO new_event_name]
    [ENABLE | DISABLE | DISABLE ON {REPLICA | SLAVE}]
    [COMMENT 'string']
    [DO event_body]
```

**Purpose:** Change one or more characteristics of an existing event without
dropping/recreating. Clause syntaxes match `CREATE EVENT` (see
`stored-objects.md`). Omitted options retain existing values. The executing
user becomes the new definer.

**Key points:**
- Requires `EVENT` privilege on the database.
- `RENAME TO` renames the event; `olddb.e RENAME TO newdb.e` moves it across
  schemas (requires `EVENT` privilege on both). There is no `RENAME EVENT`
  statement.
- `DISABLE ON REPLICA` marks an event replicated from a source that must not
  run on the replica. (`DISABLE ON SLAVE` is deprecated.)
- `ON SCHEDULE` expressions may use built-in functions and user variables, but
  not stored functions, loadable functions, or table references (`SELECT FROM
  DUAL` is allowed). Same restriction as `CREATE EVENT`.
- An `ALTER EVENT` whose `DO` clause contains another `ALTER EVENT` appears to
  succeed but fails at scheduled execution time.

**Example:**
```sql
ALTER EVENT myevent
    ON SCHEDULE EVERY 12 HOUR
    STARTS CURRENT_TIMESTAMP + INTERVAL 4 HOUR
    DO TRUNCATE TABLE myschema.mytable;

ALTER EVENT olddb.myevent RENAME TO newdb.myevent;
```

---

### ALTER FUNCTION / ALTER PROCEDURE

```sql
ALTER FUNCTION func_name [characteristic ...]
ALTER PROCEDURE proc_name [characteristic ...]

characteristic: {
    COMMENT 'string'
  | LANGUAGE SQL
  | { CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIES SQL DATA }
  | SQL SECURITY { DEFINER | INVOKER }
}
```

**Purpose:** Change *characteristics* of a stored function or procedure. You
**cannot** change parameters or body with this statement — drop and recreate
for that (`DROP FUNCTION` / `CREATE FUNCTION`). See `stored-objects.md`.

**Privileges:** `ALTER ROUTINE` for the routine (granted automatically to the
creator when `automatic_sp_privileges` is enabled). If binary logging is
enabled, may also require `SUPER` (stored program binary logging rules). If the
routine's definer has `SYSTEM_USER`, the dropping/altering user needs it too.

---

### ALTER INSTANCE

```sql
ALTER INSTANCE instance_action

instance_action: {
    {ENABLE | DISABLE} INNODB REDO_LOG
  | ROTATE INNODB MASTER KEY
  | ROTATE BINLOG MASTER KEY
  | RELOAD TLS
      [FOR CHANNEL {mysql_main | mysql_admin}]
      [NO ROLLBACK ON ERROR]
  | RELOAD KEYRING
}
```

**Purpose:** Instance-level actions: redo-log toggle, master-key rotation
(InnoDB tablespace / binary log), TLS context reload, keyring reload.

**Key actions / privileges:**
- `ENABLE|DISABLE INNODB REDO_LOG` — intended only for loading data into a new
  instance. **Never disable on a production system** (unexpected stoppage can
  cause data loss/corruption). Requires exclusive backup lock; not written to
  the binary log.
- `ROTATE INNODB MASTER KEY` — rotates InnoDB tablespace encryption master key.
  Requires `ENCRYPTION_KEY_ADMIN` or `SUPER`; a keyring plugin must be
  installed. Supports concurrent DML; cannot run concurrently with
  `CREATE/ALTER TABLE ... ENCRYPTION`. Written to the binary log.
- `ROTATE BINLOG MASTER KEY` — rotates binary-log encryption master key.
  Requires `BINLOG_ENCRYPTION_ADMIN` or `SUPER`. Cannot be used if
  `binlog_encryption=OFF`. **Not** written to the binary log (run on every
  source/replica individually).
- `RELOAD TLS` — reconfigures TLS context from current system-variable values.
  Requires `CONNECTION_ADMIN`. `FOR CHANNEL` selects `mysql_main` (default) or
  `mysql_admin`. By default rolls back on error; `NO ROLLBACK ON ERROR` keeps
  the partial context and disables encryption for new connections on failure.
  Not replicated.
- `RELOAD KEYRING` — re-reads the keyring component config and reinitializes
  in-memory data. Requires `ENCRYPTION_KEY_ADMIN`. Only reconfigures the
  currently installed component (does not switch components). Not replicated.

**Example:**
```sql
ALTER INSTANCE RELOAD TLS FOR CHANNEL mysql_main NO ROLLBACK ON ERROR;
ALTER INSTANCE ROTATE INNODB MASTER KEY;
```

---

### ALTER LOGFILE GROUP

```sql
ALTER LOGFILE GROUP logfile_group
    ADD UNDOFILE 'file_name'
    [INITIAL_SIZE [=] size]
    [WAIT]
    ENGINE [=] engine_name
```

**Purpose:** NDB Cluster only — adds an undo file to an existing log file
group. Exactly one `ADD UNDOFILE` clause per statement; no `DROP UNDOFILE`
exists. `WAIT` is parsed and ignored. `engine_name` must be `NDB` or
`NDBCLUSTER` (equivalent).

**Limits:** `INITIAL_SIZE` default 128M; minimum 1M; maximum 4G on 32-bit
systems. `UNDO_BUFFER_SIZE` memory comes from the global pool sized by
`SharedGlobalMemory`.

**Example:**
```sql
ALTER LOGFILE GROUP lg_3
    ADD UNDOFILE 'undo_10.dat'
    INITIAL_SIZE=32M
    ENGINE=NDBCLUSTER;
```

---

### ALTER SERVER

```sql
ALTER SERVER server_name
    OPTIONS (option [, option] ...)
```

**Purpose:** Adjust server definition options for the FEDERATED storage engine
(originally created with `CREATE SERVER`). Updates the `mysql.servers` table.

**Privileges:** `SUPER`. Causes an implicit commit. Not written to the binary
log.

**Example:**
```sql
ALTER SERVER s OPTIONS (USER 'sally');
```

---

### ALTER TABLESPACE

```sql
ALTER [UNDO] TABLESPACE tablespace_name
    -- NDB only:
    {ADD | DROP} DATAFILE 'file_name'
        [INITIAL_SIZE [=] size]
        [WAIT]
    -- InnoDB and NDB:
    [RENAME TO tablespace_name]
    -- InnoDB only:
    [AUTOEXTEND_SIZE [=] 'value']
    [SET {ACTIVE | INACTIVE}]
    [ENCRYPTION [=] {'Y' | 'N'}]
    -- InnoDB and NDB:
    [ENGINE [=] engine_name]
    -- Reserved for future use:
    [ENGINE_ATTRIBUTE [=] 'string']
```

**Purpose:** Manage NDB and InnoDB tablespaces — add/drop NDB data files,
rename an NDB/InnoDB general tablespace, encrypt an InnoDB general tablespace
or the `mysql` system tablespace, mark an InnoDB undo tablespace active/
inactive.

**Key points:**
- `UNDO` keyword is used with `SET {ACTIVE|INACTIVE}` to mark InnoDB undo
  tablespaces.
- `ADD/DROP DATAFILE` is NDB-only (not InnoDB). Once created, an NDB data
  file's size cannot be changed; add more files instead. A dropped data file
  must be empty (no extents used).
- `RENAME TO` runs in autocommit regardless of `autocommit`; cannot run while
  `LOCK TABLES` or `FLUSH TABLES WITH READ LOCK` is in effect for tables in
  the tablespace. Requires `CREATE TABLESPACE` privilege (InnoDB general).
- `AUTOEXTEND_SIZE` must be a multiple of 4MB; default 0 (implicit behavior).
- `ENCRYPTION` requires a keyring plugin. With
  `table_encryption_privilege_check` enabled, `TABLE_ENCRYPTION_ADMIN` is
  required to deviate from `default_table_encryption`. Enabling fails if any
  table belongs to a schema with `DEFAULT ENCRYPTION='N'`, and vice versa.
  Uses `INPLACE` algorithm (concurrent DML OK, DDL blocked).
- `ENGINE` is deprecated; only valid for the two NDB/InnoDB undo cases shown.

**Example:**
```sql
ALTER TABLESPACE ts1 ENCRYPTION='Y';
ALTER UNDO TABLESPACE undo_003 SET INACTIVE;
ALTER TABLESPACE ts1 RENAME TO ts1_new;
```

---

### ALTER VIEW

```sql
ALTER
    [ALGORITHM = {UNDEFINED | MERGE | TEMPTABLE}]
    [DEFINER = user]
    [SQL SECURITY { DEFINER | INVOKER }]
    VIEW view_name [(column_list)]
    AS select_statement
    [WITH [CASCADED | LOCAL] CHECK OPTION]
```

**Purpose:** Change the definition of an existing view (must exist). Syntax
mirrors `CREATE VIEW` (see `ddl-dml.md`). Requires `CREATE VIEW` and `DROP`
privileges for the view, plus column privileges for the `SELECT`. Permitted
only to the definer or users with `SET_ANY_DEFINER` / `ALLOW_NONEXISTENT_DEFINER`.

---

### CREATE DATABASE (ENCRYPTION note)

See `ddl-dml.md` for the base statement. The `ENCRYPTION` option here defines
the *default database encryption* inherited by newly created tables:
```sql
CREATE DATABASE d
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_ai_ci
    ENCRYPTION='Y';
```
If `ENCRYPTION` is omitted, the value comes from `default_table_encryption`.
With `table_encryption_privilege_check` enabled, `TABLE_ENCRYPTION_ADMIN` is
required to deviate. `READ ONLY` is **not** permitted in `CREATE DATABASE`
(use `ALTER DATABASE` after creation).

---

### CREATE EVENT

Fully documented in `stored-objects.md`. Synopsis (Chapter 15.1.13):
```sql
CREATE
    [DEFINER = user]
    EVENT [IF NOT EXISTS] event_name
    ON SCHEDULE schedule
    [ON COMPLETION [NOT] PRESERVE]
    [ENABLE | DISABLE | DISABLE ON {REPLICA | SLAVE}]
    [COMMENT 'string']
    DO event_body;

schedule: {
    AT timestamp [+ INTERVAL interval] ...
  | EVERY interval
      [STARTS timestamp [+ INTERVAL interval] ...]
      [ENDS   timestamp [+ INTERVAL interval] ...]
}
```
Requires `EVENT` privilege. Event does not run unless the Event Scheduler is
enabled. See `stored-objects.md` for full semantics.

---

### CREATE FUNCTION (stored)

Fully documented in `stored-objects.md` (Chapter 15.1.17 covers both
`CREATE PROCEDURE` and `CREATE FUNCTION`). Use `ALTER FUNCTION` (above) to
change characteristics only.

---

### CREATE LOGFILE GROUP

```sql
CREATE LOGFILE GROUP logfile_group
    ADD UNDOFILE 'undo_file'
    [INITIAL_SIZE [=] initial_size]
    [UNDO_BUFFER_SIZE [=] undo_buffer_size]
    [REDO_BUFFER_SIZE [=] redo_buffer_size]
    [NODEGROUP [=] nodegroup_id]
    [WAIT]
    [COMMENT [=] 'string']
    ENGINE [=] engine_name
```

**Purpose:** NDB Cluster only — creates a log file group with a single undo
file. Exactly one `ADD UNDOFILE` clause. Only one log file group per NDB
Cluster instance at a time. `engine_name` must be `NDB`/`NDBCLUSTER`.

**Limits:** `INITIAL_SIZE` default 128M, min 1M, max 4G on 32-bit.
`UNDO_BUFFER_SIZE` default 8M, max 600M; memory comes from the
`SharedGlobalMemory` global pool. `REDO_BUFFER_SIZE`, `NODEGROUP`, `WAIT`, and
`COMMENT` are parsed but ignored in MySQL 8.4.

**Example:**
```sql
CREATE LOGFILE GROUP lg1
    ADD UNDOFILE 'undo.dat'
    INITIAL_SIZE = 10M
    ENGINE = NDB;
```

---

### CREATE SERVER

```sql
CREATE SERVER server_name
    FOREIGN DATA WRAPPER wrapper_name
    OPTIONS (option [, option] ...)

option: {
    HOST character-literal
  | DATABASE character-literal
  | USER character-literal
  | PASSWORD character-literal
  | SOCKET character-literal
  | OWNER character-literal
  | PORT numeric-literal
}
```

**Purpose:** Define a server for use with the FEDERATED storage engine; inserts
a row into `mysql.servers`. `server_name` is global (not schema-qualified),
≤64 chars, case-insensitive. `OWNER` is parsed but has no effect.

**Privileges:** `SUPER`. Causes an implicit commit. Not written to the binary
log. Character literals ≤64 chars (silently truncated); numeric literals 0–9999.

**Example:**
```sql
CREATE SERVER s
    FOREIGN DATA WRAPPER mysql
    OPTIONS (USER 'Remote', HOST 'your_host', DATABASE 'test', PORT 3306);

CREATE TABLE t (s1 INT) ENGINE=FEDERATED CONNECTION='s';
```

---

### CREATE SPATIAL REFERENCE SYSTEM

```sql
CREATE OR REPLACE SPATIAL REFERENCE SYSTEM
    srid srs_attribute ...
CREATE SPATIAL REFERENCE SYSTEM
    [IF NOT EXISTS]
    srid srs_attribute ...

srs_attribute: {
    NAME 'srs_name'
  | DEFINITION 'definition'
  | ORGANIZATION 'org_name' IDENTIFIED BY org_id
  | DESCRIPTION 'description'
}
-- srid, org_id: 32-bit unsigned integer
```

**Purpose:** Create a spatial reference system (SRS) definition in the data
dictionary. Inspect via `INFORMATION_SCHEMA.ST_SPATIAL_REFERENCE_SYSTEMS`.

**Key points:**
- Requires `SUPER`.
- `OR REPLACE` replaces an existing SRS with the same SRID, **unless** a column
  depends on that SRID (error `SR005`). Identify dependents via
  `INFORMATION_SCHEMA.ST_GEOMETRY_COLUMNS WHERE SRS_ID=...`.
- `IF NOT EXISTS` keeps the existing definition and emits a warning.
- SRID 0 is valid but cannot be used with `CREATE`/`DROP`/`ALTER` SRS.
- Reserved SRID ranges (warning if used): `[0, 32767]`,
  `[60000000, 69999999]`, `[2000000000, 2147483647]`.

**Example:**
```sql
CREATE OR REPLACE SPATIAL REFERENCE SYSTEM 4326
    NAME 'WGS 84'
    DEFINITION 'GEOGCS["WGS 84",...]'
    ORGANIZATION 'EPSG' IDENTIFIED BY 4326;
```

---

### CREATE TABLESPACE

```sql
CREATE [UNDO] TABLESPACE tablespace_name
    -- InnoDB and NDB:
    [ADD DATAFILE 'file_name']
    [AUTOEXTEND_SIZE [=] value]
    -- InnoDB only:
    [FILE_BLOCK_SIZE = value]
    [ENCRYPTION [=] {'Y' | 'N'}]
    -- NDB only:
    USE LOGFILE GROUP logfile_group
    [EXTENT_SIZE [=] extent_size]
    [INITIAL_SIZE [=] initial_size]
    [MAX_SIZE [=] max_size]
    [NODEGROUP [=] nodegroup_id]
    [WAIT]
    [COMMENT [=] 'string']
    -- InnoDB and NDB:
    [ENGINE [=] engine_name]
    -- Reserved for future use:
    [ENGINE_ATTRIBUTE [=] 'string']
```

**Purpose:** Create a general or undo tablespace (InnoDB) or an NDB Disk Data
tablespace. After creating an InnoDB general tablespace, assign tables with
`CREATE TABLE ... TABLESPACE [=] name` or `ALTER TABLE ... TABLESPACE [=] name`.

**Key points:**
- `UNDO` keyword required to create an undo tablespace; only undo tablespaces
  created this way can be dropped with `DROP UNDO TABLESPACE`.
- `ADD DATAFILE` is optional for InnoDB general tablespaces. `FILE_BLOCK_SIZE`
  is required for compressed-row tablespaces (must match
  `innodb_page_size` × `KEY_BLOCK_SIZE`).
- NDB tablespaces require `USE LOGFILE GROUP` and a previously created log
  file group.
- `ENCRYPTION` requires a keyring plugin; see `ALTER TABLESPACE` for privilege
  rules.
- `tablespace_name` is case-sensitive in InnoDB.

**Examples:**
```sql
-- InnoDB general tablespace
CREATE TABLESPACE `ts1` ADD DATAFILE 'ts1.ibd' ENGINE=InnoDB;

-- InnoDB undo tablespace
CREATE UNDO TABLESPACE undo_003 ADD DATAFILE 'undo_003.ibu';

-- Compressed table tablespace
CREATE TABLESPACE `ts2` ADD DATAFILE 'ts2.ibd' FILE_BLOCK_SIZE=8192 ENGINE=InnoDB;
CREATE TABLE t4 (c1 INT PRIMARY KEY) TABLESPACE ts2
    ROW_FORMAT=COMPRESSED KEY_BLOCK_SIZE=8;

-- NDB Disk Data tablespace
CREATE TABLESPACE myts
    ADD DATAFILE 'mydata-1.dat'
    USE LOGFILE GROUP mylg
    ENGINE=NDB;
```

---

### CREATE TRIGGER

Fully documented in `stored-objects.md` (Chapter 15.1.22). Synopsis:
```sql
CREATE
    [DEFINER = user]
    TRIGGER [IF NOT EXISTS] trigger_name
    trigger_time trigger_event
    ON tbl_name FOR EACH ROW
    [trigger_order]
    trigger_body

trigger_time:  { BEFORE | AFTER }
trigger_event: { INSERT | UPDATE | DELETE }
trigger_order: { FOLLOWS | PRECEDES } other_trigger_name
```
`tbl_name` must be a permanent table (not TEMPORARY, not a view). Requires
`TRIGGER` privilege. `INSERT` trigger fires for `INSERT`, `LOAD DATA`,
`REPLACE`; `DELETE` trigger does **not** fire for `DROP TABLE`/`TRUNCATE`/
partition drop.

---

### DROP DATABASE

See `ddl-dml.md`. Synopsis (Chapter 15.1.24):
```sql
DROP {DATABASE | SCHEMA} [IF EXISTS] db_name;
```
Drops all tables and the database; privileges granted specifically for the
database are **not** automatically dropped. Removes only MySQL-created files
(`.BAK .DAT .HSH .MRG .MYD .MYI .cfg .db .ibd .ndb`); other files block
directory removal. Does not remove TEMPORARY tables (they vanish at session
end). Returns the number of tables removed.

---

### DROP EVENT

```sql
DROP EVENT [IF EXISTS] event_name
```
Drops the event; it immediately ceases being active and is deleted completely.
Requires `EVENT` privilege on the schema. `IF EXISTS` converts the
"Unknown event" error to a warning.

---

### DROP FUNCTION / DROP PROCEDURE

```sql
DROP {PROCEDURE | FUNCTION} [IF EXISTS] sp_name
```
Drops a stored routine. Requires `ALTER ROUTINE` (auto-granted to creator when
`automatic_sp_privileges` is enabled). If the routine's definer has
`SYSTEM_USER`, the dropping user needs it too. `IF EXISTS` is a MySQL
extension (warning instead of error). To drop *loadable* (plugin) functions,
see the separate `DROP FUNCTION` for loadable functions (Chapter 15.7.4.2),
which has different semantics.

---

### DROP INDEX

See `ddl-dml.md`. Synopsis (Chapter 15.1.27):
```sql
DROP INDEX index_name ON tbl_name
    [algorithm_option | lock_option] ...

algorithm_option: ALGORITHM [=] {DEFAULT | INPLACE | COPY}
lock_option:     LOCK [=] {DEFAULT | NONE | SHARED | EXCLUSIVE}
```
Mapped to `ALTER TABLE ... DROP INDEX`. To drop a primary key, the index name
is the quoted identifier `` `PRIMARY` ``.

---

### DROP LOGFILE GROUP

```sql
DROP LOGFILE GROUP logfile_group
    ENGINE [=] engine_name
```
NDB Cluster only. Drops a log file group and its undo log files. `ENGINE`
must be `NDB`/`NDBCLUSTER`. Useful only with NDB Disk Data storage.

---

### DROP SERVER

```sql
DROP SERVER [IF EXISTS] server_name
```
Deletes the row from `mysql.servers`. Requires `SUPER`. Dropping a server does
**not** affect FEDERATED tables that already used its connection info. Causes
an implicit commit. Not written to the binary log.

---

### DROP SPATIAL REFERENCE SYSTEM

```sql
DROP SPATIAL REFERENCE SYSTEM
    [IF EXISTS]
    srid
-- srid: 32-bit unsigned integer
```
Requires `SUPER`. Fails with `SR005` if any column depends on the SRID (check
`INFORMATION_SCHEMA.ST_GEOMETRY_COLUMNS`). SRID 0 cannot be dropped. Reserved
SRID ranges produce a warning. System-installed SRSs may be recreated on
upgrade if dropped.

**Example:**
```sql
DROP SPATIAL REFERENCE SYSTEM 4120;
```

---

### DROP TABLE / DROP TABLESPACE / DROP TRIGGER / DROP VIEW

See `ddl-dml.md` for `DROP TABLE` and `DROP VIEW`. Synopsis additions:

```sql
-- 15.1.32
DROP [TEMPORARY] TABLE [IF EXISTS] tbl_name [, tbl_name] ...
    [RESTRICT | CASCADE];

-- 15.1.33
DROP [UNDO] TABLESPACE tablespace_name;

-- 15.1.34
DROP TRIGGER [IF EXISTS] [schema_name.]trigger_name;

-- 15.1.35
DROP VIEW [IF EXISTS] view_name [, view_name] ... [RESTRICT | CASCADE];
```

**DROP TABLE notes:** `TEMPORARY` restricts to temp tables, skips access
checks, and does **not** cause an implicit commit. `RESTRICT`/`CASCADE` are
permitted for portability but do nothing. Dropping a table also drops its
triggers. Not supported with all `innodb_force_recovery` settings.

**DROP TABLESPACE notes:** For InnoDB general tablespaces, all tables must be
dropped first or the statement errors. For NDB, all data files must be removed
first via `ALTER TABLESPACE ... DROP DATAFILE`. `UNDO` must be specified to
drop an undo tablespace, which must be empty. `tablespace_name` is
case-sensitive.

**DROP TRIGGER notes:** Requires `TRIGGER` privilege on the table. Schema is
optional (defaults to default schema).

**DROP VIEW notes:** MySQL 8.4 behavior change — if any named view does not
exist, the statement fails and drops nothing (earlier versions dropped the
existing ones). Use `IF EXISTS` for safe cross-version replication.

---

### RENAME TABLE

```sql
RENAME TABLE
    tbl_name TO new_tbl_name
    [, tbl_name2 TO new_tbl_name2] ...
```

**Purpose:** Rename one or more tables atomically (left to right). Requires
`ALTER` and `DROP` on the old table, `CREATE` and `INSERT` on the new table.
Equivalent to `ALTER TABLE old RENAME new` for a single rename, but can rename
multiple tables in one statement.

**Key points:**
- Renames are performed left to right, enabling table-name swaps via an
  intermediary:
  ```sql
  RENAME TABLE old_table TO tmp_table,
                new_table TO old_table,
                tmp_table TO new_table;
  ```
- Can move a table across databases:
  `RENAME TABLE current_db.t TO other_db.t;` (effectively renames the
  database when applied to all its tables; the original empty db remains).
- A table with triggers **cannot** be renamed across databases
  (`ER_TRG_IN_WRONG_SCHEMA`).
- Cannot rename TEMPORARY tables (use `ALTER TABLE ... RENAME`).
- Works for views, except views cannot be renamed across databases.
- Privileges granted specifically for the renamed table are **not** migrated.
- Internally generated FK constraint names prefixed `tbl_name_ibfk_` and CHECK
  constraint names prefixed `tbl_name_chk_` are renamed to reflect the new
  table name. FK names pointing *to* the renamed table are auto-updated unless
  a name conflict occurs.
- Metadata locks are acquired in name order.
- If any rename fails, the whole statement fails and no changes are made.

**Example:**
```sql
RENAME TABLE old_table TO new_table;
```

---

### TRUNCATE TABLE

See `ddl-dml.md`. Synopsis (Chapter 15.1.37):
```sql
TRUNCATE [TABLE] tbl_name;
```
Empties a table by drop-and-recreate. Requires `DROP` privilege. Bypasses
DML path: no `ON DELETE` triggers fire; cannot be used on InnoDB/NDB tables
that are parents in a foreign-key relationship from other tables (same-table
FKs are allowed); cannot be rolled back as DML (atomic DDL still applies on
server halt). Cannot run while the session holds an active table lock. Does
not return a meaningful affected-row count ("0 rows affected"). Resets
`AUTO_INCREMENT`.

---

## 15.2 Data Manipulation Statements (Extended)

### CALL

Fully documented in `stored-objects.md`. Synopsis (Chapter 15.2.1):
```sql
CALL sp_name([parameter[,...]])
CALL sp_name[()]
```
Invokes a stored procedure. Procedures with no arguments may be called without
parentheses (`CALL p` ≡ `CALL p()`). `OUT`/`INOUT` parameters pass values back
via user variables. In prepared `CALL`, `?` placeholders work for all
parameter modes. `CLIENT_MULTI_RESULTS` is enabled by default (each `CALL`
returns a final status result in addition to any result sets).

---

### DO

```sql
DO expr [, expr] ...
```

**Purpose:** Execute expressions without returning a result set. Shorthand for
`SELECT expr, ...` when you do not care about the result; slightly faster.
Primarily useful with side-effect functions (e.g. `RELEASE_LOCK()`,
`SLEEP()`). Useful inside stored functions/triggers, which prohibit
result-set-producing statements.

**Constraint:** Executes expressions only — cannot reference tables. `DO id
FROM t1` is invalid.

**Example:**
```sql
DO SLEEP(5);          -- pauses without producing a result set
DO RELEASE_LOCK('mylock');
```

---

### EXCEPT / INTERSECT / UNION (set operations)

```sql
-- EXCEPT
query_expression_body EXCEPT [ALL | DISTINCT] query_expression_body
    [EXCEPT [ALL | DISTINCT] query_expression_body] ...

-- INTERSECT
query_expression_body INTERSECT [ALL | DISTINCT] query_expression_body
    [INTERSECT [ALL | DISTINCT] query_expression_body] ...

-- UNION
query_expression_body UNION [ALL | DISTINCT] query_block
    [UNION [ALL | DISTINCT] query_expression_body] ...
```

**Purpose:** Combine result sets of multiple query blocks. Each operand may be
`SELECT`, `TABLE`, or `VALUES`. If neither `ALL` nor `DISTINCT` is given, the
default is `DISTINCT`.

**Semantics:**
- `UNION` combines (duplicates removed unless `ALL`).
- `INTERSECT` returns rows common to all operands. `INTERSECT ALL` keeps
  duplicates up to the minimum count across operands; max duplicates per
  unique row in the left table is 4294967295.
- `EXCEPT` returns rows from the first operand not found in the second.
  `EXCEPT` is **not commutative** (order matters). `EXCEPT ALL` removes one
  match in the first operand for each match in the second.

**Precedence:** `INTERSECT` binds tighter than `UNION` and `EXCEPT`, so
`A EXCEPT B INTERSECT C` ≡ `A EXCEPT (B INTERSECT C)`. Use parentheses to
override.

**Constraints:** All operands must have the same number of columns. Column
types are determined as for `UNION` (Chapter 13.4). Column names come from
the first operand.

**Examples:**
```sql
TABLE a EXCEPT TABLE b;
TABLE a INTERSECT DISTINCT TABLE c;
SELECT 1,2 UNION SELECT 'a','b';
VALUES ROW(1,2) UNION VALUES ROW(10,15);
```

---

### HANDLER

```sql
HANDLER tbl_name OPEN [[AS] alias]

HANDLER tbl_name READ index_name { = | <= | >= | < | > } (value1, value2, ...)
    [WHERE where_condition] [LIMIT ...]
HANDLER tbl_name READ index_name { FIRST | NEXT | PREV | LAST }
    [WHERE where_condition] [LIMIT ...]
HANDLER tbl_name READ { FIRST | NEXT }
    [WHERE where_condition] [LIMIT ...]

HANDLER tbl_name CLOSE
```

**Purpose:** Direct, low-level access to a table's storage-engine interface
(InnoDB and MyISAM). A `HANDLER ... OPEN` table object is private to the
session and stays open until `HANDLER ... CLOSE` or session end. Bypasses
optimizer and parser, so it is faster than `SELECT` for simple lookups and
supports sequential traversal.

**Key points:**
- For a multi-column index, specify a leftmost prefix of values:
  `READ my_idx = (a_val, b_val)` (full or prefix of `col_a, col_b, col_c`).
- Reference the primary key with the quoted identifier `` `PRIMARY` ``.
- The second `READ` form scans in index order; the third scans in natural
  row order.
- An open handler is implicitly closed and loses its position when any
  session runs `FLUSH TABLES` or DDL on the table **and** the handler's
  session subsequently executes any non-`HANDLER` statement using tables.
  `TRUNCATE TABLE` closes all handlers for the table. `FLUSH TABLES ... WITH
  READ LOCK` also implicitly flushes handlers.
- `WHERE` and `LIMIT` behave like the corresponding `SELECT` clauses but
  `LIMIT` can take two numeric arguments.

**Example:**
```sql
HANDLER mytable OPEN;
HANDLER mytable READ `PRIMARY` = (42);
HANDLER mytable READ FIRST LIMIT 10;
HANDLER mytable CLOSE;
```

---

### IMPORT TABLE

```sql
IMPORT TABLE FROM sdi_file [, sdi_file] ...
```

**Purpose:** Import MyISAM tables from `.sdi` (serialized dictionary
information) metadata files and their raw table files. Faster than
mysqldump/mysql for raw-file migration.

**Privileges:** `FILE` (to read `.sdi` and table content files) plus `CREATE`
for each table.

**Key points:**
- Applies only to non-TEMPORARY MyISAM tables. Not for transactional engines,
  TEMPORARY tables, or views.
- Place `.sdi` files in `secure_file_priv` directory (or anywhere accessible
  if `secure_file_priv` is empty); place `.MYD`/`.MYI` content files in the
  target schema directory before import.
- `sdi_file` may be a literal name or a pattern (`?` / `*` in the basename
  only): `IMPORT TABLE FROM '/tmp/mysql-files/*.sdi';`
- Path resolution uses the same non-LOCAL rules as `LOAD DATA`.
- The export and import servers must share the same data-dictionary and sdi
  versions (recorded inside the `.sdi` file). Collation IDs must resolve to
  the same collations on both servers.
- Triggers are not serialized into `.sdi`; they are not restored.
- Not written to the binary log. After import, the server opens the table and
  reports warnings for any problems; use `REPAIR TABLE` to fix.

---

### INSERT ... SELECT / INSERT ... ON DUPLICATE KEY UPDATE (variants)

The base `INSERT` syntax is in `ddl-dml.md`. MySQL 8.4 adds these variants
(Chapter 15.2.7):

```sql
-- INSERT ... VALUES with row-alias and ON DUPLICATE KEY UPDATE
INSERT [LOW_PRIORITY | DELAYED | HIGH_PRIORITY] [IGNORE]
    [INTO] tbl_name
    [PARTITION (partition_name [, ...])]
    [(col_name [, ...])]
    { {VALUES | VALUE} (value_list) [, (value_list)] ...
      | VALUES row_constructor_list }
    [AS row_alias[(col_alias [, ...])]]
    [ON DUPLICATE KEY UPDATE assignment_list]

-- INSERT ... SET
INSERT ... SET assignment_list
    [AS row_alias[(col_alias [, ...])]]
    [ON DUPLICATE KEY UPDATE assignment_list]

-- INSERT ... SELECT / TABLE / VALUES (source forms)
INSERT [LOW_PRIORITY | HIGH_PRIORITY] [IGNORE]
    [INTO] tbl_name
    [PARTITION (partition_name [, ...])]
    [(col_name [, ...])]
    { SELECT ... | TABLE table_name | VALUES row_constructor_list }
    [ON DUPLICATE KEY UPDATE assignment_list]

row_constructor_list: ROW(value_list)[, ROW(value_list)] ...
assignment: col_name = value
          | [row_alias.]col_name | [tbl_name.]col_name | [row_alias.]col_alias
```

**Key variant points:**
- `VALUES ROW(...), ROW(...)` is the table-value-constructor form (see
  `VALUES` statement below — do not confuse with the `VALUES(col)` function or
  the legacy `VALUES (...)` list).
- `INSERT ... SELECT` inserts rows from another table or tables; `INSERT ...
  TABLE` inserts all rows of a single table; `INSERT ... VALUES` (row
  constructor) inserts explicit rows.
- `AS row_alias[(col_aliases)]` introduces an alias for the row(s) to be
  inserted, so `ON DUPLICATE KEY UPDATE` can refer to proposed values via
  `row_alias.col` (preferred over the deprecated `VALUES(col)` function,
  which is deprecated as of 8.0.20+).
- `ON DUPLICATE KEY UPDATE` requires the `UPDATE` privilege for updated
  columns and `SELECT` for columns only read (e.g. right-hand side of an
  assignment).
- `DELAYED` is accepted but ignored in MySQL 8.4 (generates
  `ER_WARN_LEGACY_SYNTAX_CONVERTED`).
- `PARTITION (...)` restricts which partitions accept rows; a row not
  matching the listed set causes the statement to fail with
  "Found a row not matching the given partition set".

**Example:**
```sql
INSERT INTO t (a, b)
    VALUES ROW(1, 2), ROW(3, 4)
    AS new
    ON DUPLICATE KEY UPDATE b = new.b + 1;

INSERT INTO summary SELECT region, COUNT(*) FROM sales GROUP BY region;
INSERT INTO t2 TABLE t1;
```

---

### LOAD DATA (variants)

The base statement (Chapter 15.2.9):
```sql
LOAD DATA
    [LOW_PRIORITY | CONCURRENT] [LOCAL]
    INFILE 'file_name'
    [REPLACE | IGNORE]
    INTO TABLE tbl_name
    [PARTITION (partition_name [, ...])]
    [CHARACTER SET charset_name]
    [{FIELDS | COLUMNS}
        [TERMINATED BY 'string']
        [[OPTIONALLY] ENCLOSED BY 'char']
        [ESCAPED BY 'char']
    ]
    [LINES
        [STARTING BY 'string']
        [TERMINATED BY 'string']
    ]
    [IGNORE number {LINES | ROWS}]
    [(col_name_or_user_var [, ...])]
    [SET col_name={expr | DEFAULT} [, ...]]
```

`ddl-dml.md` may not cover this; key variant notes:
- `LOCAL` reads from the client host (file sent to server, copied to the
  temp dir); non-LOCAL reads from the server host. `LOCAL` requires both
  server (`local_infile=ON`) and client support, and (non-LOCAL) requires the
  `FILE` privilege and respects `secure_file_priv`.
- With `LOCAL`, unless `REPLACE` is also given, `LOCAL` behaves like `IGNORE`
  for duplicate-key/error handling.
- `REPLACE` deletes the existing row before inserting (requires `DELETE`+
  `INSERT` privileges); `IGNORE` skips rows that would cause duplicate-key
  errors.
- `IGNORE number LINES/ROWS` skips a header count.
- `SET col_name = expr` allows preprocessing/transformation of input values
  (including referring to user variables captured in the column list).
- Cannot load files in `ucs2`, `utf16`, `utf16le`, or `utf32`.
- Statement-based replication is unsafe; replicas create a temporary
  (unencrypted) data file. Use row-based/mixed logging if encryption matters.
- `FIELDS`/`LINES` clause syntax is identical to `SELECT ... INTO OUTFILE`.

---

### LOAD XML

```sql
LOAD XML
    [LOW_PRIORITY | CONCURRENT] [LOCAL]
    INFILE 'file_name'
    [REPLACE | IGNORE]
    INTO TABLE [db_name.]tbl_name
    [CHARACTER SET charset_name]
    [ROWS IDENTIFIED BY '<tagname>']
    [IGNORE number {LINES | ROWS}]
    [(field_name_or_user_var [, ...])]
    [SET col_name={expr | DEFAULT} [, ...]]
```

**Purpose:** Read data from an XML file into a table. Complements running
`mysql --xml -e 'SELECT ...'` to produce the file. Three XML formats are
auto-detected per row:
1. Column names as attributes: `<row col1="v1" col2="v2" .../>`
2. Column names as tags: `<row><col1>v1</col1><col2>v2</col2></row>`
3. `<field name="col1">v1</field>` form (used by mysqldump)

**Key points:**
- Default row element is `<row>`; override with `ROWS IDENTIFIED BY
  '<tagname>'` (angle brackets required in the literal).
- `LOW_PRIORITY|CONCURRENT`, `LOCAL`, `REPLACE|IGNORE`, `CHARACTER SET`, and
  `SET` behave as in `LOAD DATA`.
- `field_name_or_user_var` may be a column name or a `@user_var` matching a
  field name (the `@` prefix is required for user variables).
- `IGNORE number LINES/ROWS` skips the first *number* rows.
- The `FILE` privilege (non-LOCAL) governs server-side reads only; to block
  `LOAD XML LOCAL`, start server/client with `--local-infile=OFF`.

---

### Parenthesized Query Expressions

```sql
parenthesized_query_expression:
    ( query_expression [order_by_clause] [limit_clause] )
        [order_by_clause]
        [limit_clause]
        [into_clause]

query_expression:
    query_block [set_op query_block [set_op query_block ...]]
        [order_by_clause]
        [limit_clause]
        [into_clause]

query_block: SELECT ... | TABLE | VALUES
set_op:      UNION | INTERSECT | EXCEPT
```

**Purpose:** Standard SQL parenthesization of query expressions, allowing
`ORDER BY`/`LIMIT` to be applied to inner query blocks and to whole set
expressions.

**Key points:**
- A trailing `ORDER BY`/`LIMIT` inside the parentheses applies to that query
  block before any outer set op combines it; a trailing one outside applies
  to the whole expression.
- `INTERSECT` is evaluated before `UNION`/`EXCEPT`, so
  `A EXCEPT B INTERSECT C` ≡ `A EXCEPT (B INTERSECT C)`.
- SQL-standard limit-collapsing semantics: a higher outer `LIMIT` cannot
  override a lower inner one — `(SELECT ... LIMIT 5) LIMIT 10` returns at most
  5 rows.
- May be used wherever a query expression is allowed (as a derived table, in
  joins, as a `SELECT` source, etc.).

**Examples:**
```sql
(SELECT 1 AS r UNION SELECT 2) ORDER BY r DESC LIMIT 1;
(TABLE t1 ORDER BY a) UNION (TABLE t2 ORDER BY b) ORDER BY z;
(SELECT 1 UNION SELECT 3 UNION SELECT 2)
    ORDER BY 1 LIMIT 1 OFFSET 1 INTO @var;
```

---

### REPLACE

See `ddl-dml.md` for behavior; the MySQL 8.4 full synopsis (Chapter 15.2.12)
adds `PARTITION` and `VALUES ROW()` forms:
```sql
REPLACE [LOW_PRIORITY | DELAYED]
    [INTO] tbl_name
    [PARTITION (partition_name [, ...])]
    [(col_name [, ...])]
    { {VALUES | VALUE} (value_list) [, (value_list)] ...
      | VALUES row_constructor_list }

REPLACE [LOW_PRIORITY | DELAYED]
    [INTO] tbl_name
    [PARTITION (partition_name [, ...])]
    SET assignment_list

REPLACE [LOW_PRIORITY | DELAYED]
    [INTO] tbl_name
    [PARTITION (partition_name [, ...])]
    [(col_name [, ...])]
    {SELECT ... | TABLE table_name}

row_constructor_list: ROW(value_list)[, ROW(value_list)] ...
```

**Key points:**
- `REPLACE` = `INSERT` semantics, except that on a PRIMARY KEY / UNIQUE
  collision the old row is **deleted** before the new row is inserted. Requires
  both `INSERT` and `DELETE` privileges.
- `DELAYED` is accepted but ignored in MySQL 8.4 (warning
  `ER_WARN_LEGACY_SYNTAX_CONVERTED`).
- Makes sense only if the table has a `PRIMARY KEY` or `UNIQUE` index;
  otherwise it degrades to `INSERT`.
- You cannot refer to current-row values in the new row — `SET col = col + 1`
  is interpreted as `SET col = DEFAULT(col) + 1`.
- Affected-rows count = deleted + inserted; 1 means a pure insert, >1 means
  one or more rows were replaced.
- For a generated column, the only permitted explicit value is `DEFAULT`.

---

### SELECT ... INTO (variant)

`SELECT ... INTO` (Chapter 15.2.13.1) is a `SELECT` variant that stores the
result instead of returning it to the client. `ddl-dml.md` does not cover it
explicitly:

```sql
SELECT ... INTO OUTFILE 'file_name'
    [{FIELDS | COLUMNS}
        [TERMINATED BY 'string']
        [[OPTIONALLY] ENCLOSED BY 'char']
        [ESCAPED BY 'char']
    ]
    [LINES
        [STARTING BY 'string']
        [TERMINATED BY 'string']
    ]

SELECT ... INTO DUMPFILE 'file_name'

SELECT ... INTO var_name [, var_name] ...
```

**Variants:**
- `INTO OUTFILE`: writes the result rows to a file on the **server** host
  using the field/line format above. Complement of `LOAD DATA`. Requires
  `FILE` privilege; subject to `secure_file_priv`. Cannot overwrite an
  existing file. `CHARACTER SET` of the output follows
  `character_set_database`.
- `INTO DUMPFILE`: writes a single row to a file as a single continuous
  byte stream (no column/row terminators); used for BLOB export. Errors if
  the query returns more than one row.
- `INTO @var1, @var2, ...`: assigns the columns of a single result row to
  user variables. Errors if the query returns more than one row; returns no
  result set to the client.

**Constraints:** `INTO` must not appear in a nested `SELECT` inside another
query (use a `WITH` CTE or a derived table instead). The `INTO` position can
be before `FROM`, after `FROM`, or at the end of the statement.

---

### Subqueries (note)

Chapter 15.2.15 documents subqueries in detail (scalar/row/table subqueries,
`IN`/`ANY`/`ALL`/`EXISTS`, correlated subqueries, derived tables, etc.).
Refer to that chapter and the MySQL optimizer documentation for full
semantics. Key boundaries relevant to DML authoring:
- A subquery in `WHERE`/`HAVING` may be correlated (references the outer
  query).
- You cannot `DELETE` from (or `UPDATE`) a table and select from the same
  table in a subquery in the same statement.
- A `SELECT` in a subquery can usually be replaced by a `JOIN` for
  performance; the optimizer transforms many such subqueries automatically
  (see "Optimizing Subqueries" in the manual).
- Row subqueries `(col1, col2) = (SELECT ...)` are supported via the `ROW()`
  row constructor (see Chapter 15.2.15.5).

---

### TABLE

```sql
TABLE table_name
    [ORDER BY column_name]
    [LIMIT number [OFFSET number]]
    [INTO OUTFILE 'file_name'
        [{FIELDS | COLUMNS} ...] [LINES ...]
     | INTO DUMPFILE 'file_name'
     | INTO var_name [, var_name] ...]
```

**Purpose:** Return all rows and columns of the named table. Equivalent to
`SELECT * FROM table_name`. Columns are output in table-definition order,
**except invisible columns are not shown**.

**Key points:**
- `ORDER BY` and `LIMIT [OFFSET]` behave as in `SELECT`.
- Supports the same `INTO OUTFILE` / `INTO DUMPFILE` / `INTO @var` variants
  as `SELECT`.
- Unlike `SELECT`, `TABLE` cannot have a `WHERE`, cannot project a subset of
  columns, and cannot join.
- Useful as an operand in set operations (`UNION`/`INTERSECT`/`EXCEPT`) and
  as a source in `INSERT ... TABLE t`.

**Example:**
```sql
TABLE t ORDER BY b LIMIT 3 OFFSET 2;
TABLE t1 UNION TABLE t2;
```

---

### VALUES

```sql
VALUES row_constructor_list [ORDER BY column_designator] [LIMIT number]

row_constructor_list: ROW(value_list)[, ROW(value_list)] ...
value_list:           value[, value][, ...]
column_designator:    column_index
```

**Purpose:** Standalone table-value constructor returning a result set. Each
`ROW(...)` is one row; all rows must have the same number of values. Output
columns are implicitly named `column_0`, `column_1`, ... (zero-based).

**Key points:**
- `ROW()` cannot be empty (individual values may be `NULL`).
- `DEFAULT` is **not** supported here (syntax error) — `DEFAULT` only applies
  when `VALUES` supplies rows to `INSERT`/`REPLACE`.
- `ORDER BY column_designator` uses the implicit column index (e.g.
  `ORDER BY column_1`).
- Permissive about types — you can mix types within a column.
- Do **not** confuse three distinct `VALUES` constructs:
  1. The `VALUES` **statement** (this section) — a table-value constructor.
  2. The `VALUES(...)` **function** used in `INSERT ... ON DUPLICATE KEY
     UPDATE` to refer to the proposed insert value (deprecated; prefer the
     row-alias form).
  3. The `VALUES (...)` list form used inside `INSERT`/`REPLACE` to supply
     explicit rows.
- `VALUES` can be used wherever `SELECT` can: in set operations, in joins,
  in `CREATE TABLE ... SELECT` / `CREATE VIEW ... SELECT`, and as an `INSERT`
  source.

**Example:**
```sql
VALUES ROW(1,-2,3), ROW(5,7,9), ROW(4,6,8) ORDER BY column_1 LIMIT 2;
VALUES ROW(1,2) UNION VALUES ROW(10,15);
```

---

### WITH (Common Table Expressions)

See `ddl-dml.md` for the basic CTE/recursive CTE synopsis. MySQL 8.4 full
`WITH` clause (Chapter 15.2.20):

```sql
WITH [RECURSIVE]
    cte_name [(col_name [, col_name] ...)] AS (subquery)
    [, cte_name [(col_name [, ...])] AS (subquery)] ...
```

**Permitted contexts:**
- At the start of `SELECT`, `UPDATE`, and `DELETE`:
  ```sql
  WITH ... SELECT ...
  WITH ... UPDATE ...
  WITH ... DELETE ...
  ```
- At the start of a subquery (including derived tables):
  ```sql
  SELECT ... WHERE id IN (WITH ... SELECT ...) ...
  SELECT * FROM (WITH ... SELECT ...) AS dt ...
  ```
- Immediately preceding the `SELECT` of statements that embed a `SELECT`:
  ```sql
  INSERT ... WITH ... SELECT ...
  REPLACE ... WITH ... SELECT ...
  CREATE TABLE ... WITH ... SELECT ...
  CREATE VIEW ... WITH ... SELECT ...
  DECLARE CURSOR ... WITH ... SELECT ...
  EXPLAIN ... WITH ... SELECT ...
  ```

**Key points:**
- A CTE name can be referenced multiple times and can reference other CTEs
  defined earlier in the same `WITH` clause.
- A CTE is **recursive** if its subquery references its own name. The
  `RECURSIVE` keyword is required if *any* CTE in the clause is recursive.
- Column names come from an explicit `(col1, col2)` list (if present) or from
  the first `SELECT`'s select list. The explicit list length must match the
  result column count.
- Only one `WITH` clause per level — `WITH a AS (...) WITH b AS (...)` is
  illegal; combine with a comma: `WITH a AS (...), b AS (...) ...`.
- A recursive CTE must have a termination condition; the
  `cte_max_recursion_depth` system variable bounds the recursion depth
  (default 1000). Use `SET cte_max_recursion_depth = N` to raise it.
- Recursive CTE structure: an initial (non-recursive) query block `UNION
  [ALL]` a recursive query block that references the CTE name.

**Example:**
```sql
WITH RECURSIVE n AS (
    SELECT 1 AS x
    UNION ALL
    SELECT x + 1 FROM n WHERE x < 10
)
SELECT * FROM n;

WITH cte1 AS (SELECT a, b FROM t1),
     cte2 AS (SELECT c, d FROM t2)
SELECT b, d FROM cte1 JOIN cte2 WHERE cte1.a = cte2.c;

WITH dept_avg AS (SELECT dept_id, AVG(salary) AS a FROM emp GROUP BY dept_id)
DELETE e FROM emp e JOIN dept_avg d ON e.dept_id = d.dept_id
WHERE e.salary < d.a;
```
