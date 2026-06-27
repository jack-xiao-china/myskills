---
name: show-statements
description: MySQL 8.4 SHOW Statements Reference - Chapter 15.7.7 (42 statements)
type: reference
---

# MySQL 8.4 SHOW Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.7.7

Covers the 42 SHOW statements (15.7.7.1–42). Organized by functional group. Each entry gives a short synopsis, a one-line purpose, and key options (LIKE/WHERE filtering, 8.4 terminology changes).

## 8.4 Terminology Changes (Important)

MySQL 8.4 completes the source/replica terminology migration. Statements using legacy `MASTER`/`SLAVE` keywords are removed or replaced:

- `SHOW MASTER STATUS` → `SHOW BINARY LOG STATUS` (15.7.7.1; 15.7.7.24 "no longer supported")
- `SHOW SLAVE HOSTS` → `SHOW REPLICAS` (15.7.7.36)
- `SHOW SLAVE STATUS` → `SHOW REPLICA STATUS` (15.7.7.35)
- Privilege names: `REPLICATION CLIENT` / `REPLICATION SLAVE` (legacy `SUPER` deprecated)

All SHOW statements support `LIKE 'pattern'` (match a column) or `WHERE expr` (general row filtering) where a result set is produced. See Section 28.8 "Extensions to SHOW Statements".

---

## Group 1: Logging & Replication

### SHOW BINARY LOG STATUS  (15.7.7.1)

```sql
SHOW BINARY LOG STATUS
```

**Purpose:** Status of binary log files on the source server (file, position, GTID set).
**Privilege:** REPLICATION CLIENT (or deprecated SUPER).
**8.4:** Replaces the removed `SHOW MASTER STATUS` (15.7.7.24). Output columns: `File`, `Position`, `Binlog_Do_DB`, `Binlog_Ignore_DB`, `Executed_Gtid_Set`.

---

### SHOW BINARY LOGS  (15.7.7.2)

```sql
SHOW BINARY LOGS
```

**Purpose:** List binary log files with size and encryption flag.
**Privilege:** REPLICATION CLIENT (or deprecated SUPER).
**Output:** `Log_name`, `File_size`, `Encrypted` (Yes/No). Encrypted files include a 512-byte header in `File_size`. Used with `PURGE BINARY LOGS`.

---

### SHOW BINLOG EVENTS  (15.7.7.3)

```sql
SHOW BINLOG EVENTS
    [IN 'log_name']
    [FROM pos]
    [LIMIT [offset,] row_count]
```

**Purpose:** Display events in a binary log.
**Privilege:** REPLICATION SLAVE.
**Notes:** Without `IN`, shows the first binary log. Without `LIMIT`, may consume heavy resources — prefer `mysqlbinlog`. Does not work on relay logs (use `SHOW RELAYLOG EVENTS`). Output: `Log_name`, `Pos`, `Event_type`, `Server_id`, `End_log_pos`, `Info`. Some variable-setting events are omitted; use `mysqlbinlog` for full coverage.

---

### SHOW RELAYLOG EVENTS  (15.7.7.34)

```sql
SHOW RELAYLOG EVENTS
    [IN 'log_name']
    [FROM pos]
    [LIMIT [offset,] row_count]
    [FOR CHANNEL channel]
```

**Purpose:** Display events in a relay log file (replica side).
**Privilege:** REPLICATION SLAVE.
**Notes:** Syntax mirrors `SHOW BINLOG EVENTS` plus an optional `FOR CHANNEL`. Applies to relay logs only.

---

### SHOW REPLICAS  (15.7.7.36)

```sql
SHOW REPLICAS
```

**Purpose:** List replicas currently registered with the source.
**Privilege:** REPLICATION SLAVE.
**8.4:** Replaces `SHOW SLAVE HOSTS`. Output: `Server_id`, `Host`, `Port`, `Source_id`, `Replica_UUID`. `User`/`Password` columns appear only if source started with `--show-replica-auth-info`.

---

### SHOW REPLICA STATUS  (15.7.7.35)

```sql
SHOW REPLICA STATUS [FOR CHANNEL channel]
```

**Purpose:** Status of replica I/O and SQL threads (source host, log positions, errors, GTID).
**Privilege:** REPLICATION CLIENT (or deprecated SUPER).
**8.4:** Replaces `SHOW SLAVE STATUS`. Nonblocking; returns immediately even if `STOP REPLICA` is concurrent. Use `\G` for readable vertical output. Returns many columns including `Replica_IO_Running`, `Replica_SQL_Running`, `Source_Host`, `Last_Error`, `Auto_Position`, etc.

---

## Group 2: Metadata

### SHOW CHARACTER SET  (15.7.7.4)

```sql
SHOW {CHARACTER SET | CHARSET}
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List available character sets.
**Output:** `Charset`, `Description`, `Default collation`, `Maxlen`. Also available via `INFORMATION_SCHEMA.CHARACTER_SETS`. Internal filename charset not shown.

---

### SHOW COLLATION  (15.7.7.5)

```sql
SHOW COLLATION
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List collations supported by the server.
**Output:** `Collation`, `Charset`, `Id`, `Default`, `Compiled`, `Sortlen`, `Pad_attribute` (NO PAD or PAD SPACE). Also via `INFORMATION_SCHEMA.COLLATIONS`.

---

### SHOW DATABASES  (15.7.7.15)

```sql
SHOW DATABASES
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List databases on the server.
**Privilege:** SHOW DATABASES (or any privilege on a database). Only databases for which you have privilege are shown unless you have SHOW DATABASES privilege. Also via `INFORMATION_SCHEMA.SCHEMATA`.

---

### SHOW ENGINES  (15.7.7.17)

```sql
SHOW ENGINES
```

**Purpose:** List storage engines and their support level.
**Output:** `Engine`, `Support` (YES/DEFAULT/NO/DISABLED), `Comment`, `Transactions`, `XA`, `Savepoints`. Also via `INFORMATION_SCHEMA.ENGINES`.

---

### SHOW ENGINE  (15.7.7.16)

```sql
SHOW ENGINE engine_name {STATUS | MUTEX}
```

**Purpose:** Display engine-specific status or mutex information.
**Notes:** `SHOW ENGINE INNODB STATUS` shows InnoDB monitor output; `SHOW ENGINE INNODB MUTEX` shows mutex/ RW-lock statistics. `SHOW ENGINE {NDB | NDBCLUSTER} STATUS` for Cluster.

---

### SHOW TABLES  (15.7.7.39)

```sql
SHOW [EXTENDED] [FULL] TABLES
    [{FROM | IN} db_name]
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List tables (and views) in a database.
**Options:** `FULL` adds a `Table_type` column (BASE TABLE / VIEW / SYSTEM VIEW). `EXTENDED` includes hidden tables. Default database used if `FROM` omitted. Also via `INFORMATION_SCHEMA.TABLES`.

---

### SHOW TABLE STATUS  (15.7.7.38)

```sql
SHOW [EXTENDED] TABLE STATUS
    [{FROM | IN} db_name]
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** Table properties (engine, row format, row count, data/index length, etc.).
**Output:** `Name`, `Engine`, `Version`, `Row_format`, `Rows`, `Avg_row_length`, `Data_length`, `Max_data_length`, `Index_length`, `Data_free`, `Auto_increment`, `Create_time`, `Update_time`, `Check_time`, `Collation`, `Checksum`, `Create_options`, `Comment`. `Rows` is an estimate for InnoDB. Also via `INFORMATION_SCHEMA.TABLES`.

---

### SHOW COLUMNS  (15.7.7.6)

```sql
SHOW [EXTENDED] [FULL] {COLUMNS | FIELDS}
    {FROM | IN} tbl_name
    [{FROM | IN} db_name]
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** Column information for a table or view.
**Options:** `EXTENDED` includes internal hidden columns; `FULL` adds `Collation`, `Privileges`, `Comment`. `db_name.tbl_name` syntax equivalent to `FROM tbl_name FROM db_name`. Also via `INFORMATION_SCHEMA.COLUMNS`.
**Output:** `Field`, `Type`, `Collation` (FULL), `Null`, `Key` (PRI/UNI/MUL/empty), `Default`, `Extra`, `Privileges` (FULL), `Comment` (FULL). Only columns you have some privilege on are shown.

---

### SHOW INDEX  (15.7.7.23)

```sql
SHOW [EXTENDED] {INDEX | INDEXES | KEYS}
    {FROM | IN} tbl_name
    [{FROM | IN} db_name]
    [WHERE expr]
```

**Purpose:** Table index information (ODBC SQLStatistics-like).
**Options:** `EXTENDED` includes internal hidden indexes. Supports `WHERE` (not `LIKE`). Privilege: some privilege on any column in the table.
**Output:** `Table`, `Non_unique`, `Key_name`, `Seq_in_index`, `Column_name`, `Collation` (A/D/NULL), `Cardinality`, `Sub_part`, `Packed`, `Null`, `Index_type` (BTREE/FULLTEXT/HASH/RTREE), `Comment`, `Index_comment`, `Visible`, `Expression` (for functional key parts).

---

### SHOW OPEN TABLES  (15.7.7.25)

```sql
SHOW [EXTENDED] OPEN TABLES
    [{FROM | IN} db_name]
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List non-TEMPORARY tables currently open in the table cache.
**Output:** `Database`, `Table`, `In_use`, `Name_locked`. `In_use` is the count of table locks / cached entries. Requires no special privilege beyond connection.

---

### SHOW TRIGGERS  (15.7.7.40)

```sql
SHOW [FULL] TRIGGERS
    [{FROM | IN} db_name]
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List triggers (event, timing, table, statement).
**Output:** `Trigger`, `Event`, `Table`, `Statement`, `Timing`, `Created`, `sql_mode`, `Definer`, `character_set_client`, `collation_connection`, `Database Collation`. Also via `INFORMATION_SCHEMA.TRIGGERS`. Requires TRIGGER privilege for the table.

---

### SHOW EVENTS  (15.7.7.19)

```sql
SHOW EVENTS
    [{FROM | IN} db_name]
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List scheduled events (event scheduler).
**Output:** `Db`, `Name`, `Definer`, `Time zone`, `Type`, `Execute at`, `Interval value`, `Interval field`, `Starts`, `Ends`, `Status`, `Originator`, `character_set_client`, `collation_connection`, `Database Collation`. Also via `INFORMATION_SCHEMA.EVENTS`. The event scheduler thread appears in `SHOW PROCESSLIST` as `event_scheduler`.

---

## Group 3: CREATE Reproduction

### SHOW CREATE DATABASE  (15.7.7.7)

```sql
SHOW CREATE DATABASE [IF NOT EXISTS] db_name
```

**Purpose:** Show the CREATE DATABASE statement that recreates the given database.
**Notes:** Includes character set / collation / encryption. `IF NOT EXISTS` (8.0+) emits the matching clause. For hidden schemas, output may show a synthetic statement.

---

### SHOW CREATE EVENT  (15.7.7.8)

```sql
SHOW CREATE EVENT event_name
```

**Purpose:** Show the CREATE EVENT statement that recreates a scheduled event.
**Output:** `Event`, `sql_mode`, `time_zone`, `Create Event`, `character_set_client`, `collation_connection`, `Database Collation`. Definer/host preserved.

---

### SHOW CREATE FUNCTION  (15.7.7.9)

```sql
SHOW CREATE FUNCTION func_name
```

**Purpose:** Show the CREATE FUNCTION statement for a stored function.
**Output:** `Function`, `sql_mode`, `Create Function`, `character_set_client`, `collation_connection`, `Database Collation`. Requires the routine be accessible (SELECT on `mysql.proc` historically; now metadata in data dictionary).

---

### SHOW CREATE PROCEDURE  (15.7.7.10)

```sql
SHOW CREATE PROCEDURE proc_name
```

**Purpose:** Show the CREATE PROCEDURE statement for a stored procedure.
**Output:** `Procedure`, `sql_mode`, `Create Procedure`, `character_set_client`, `collation_connection`, `Database Collation`. Same access rules as SHOW CREATE FUNCTION.

---

### SHOW CREATE TRIGGER  (15.7.7.12)

```sql
SHOW CREATE TRIGGER trigger_name
```

**Purpose:** Show the CREATE TRIGGER statement that recreates a trigger.
**Output:** `Trigger`, `sql_mode`, `SQL Original Statement`, `character_set_client`, `collation_connection`, `Database Collation`, `Created`. Requires TRIGGER privilege for the associated table.

---

### SHOW CREATE USER  (15.7.7.13)

```sql
SHOW CREATE USER user
```

**Purpose:** Show the CREATE USER / ALTER USER statement that recreates an account, including password hashing, TLS, resource limits, and password policy.
**Notes:** Output reflects current account attributes (not the original creation). Sensitive values (passwords) are redacted unless the caller has SELECT on `mysql.user` system table. Format: `'user'@'host'`.

---

### SHOW CREATE VIEW  (15.7.7.14)

```sql
SHOW CREATE VIEW view_name
```

**Purpose:** Show the CREATE VIEW statement for a view.
**Output:** `View`, `Create View`, `character_set_client`, `collation_connection`. Requires some privilege on the underlying columns. The SQL_MODE in effect at view creation is preserved in the definition.

---

## Group 4: Functions & Procedures

### SHOW FUNCTION CODE  (15.7.7.20)

```sql
SHOW FUNCTION CODE func_name
```

**Purpose:** Show internal implementation (instruction list) of a stored function.
**Notes:** Available only in debug builds (`--with-debug`). Each row: `Pos`, `Instruction`, `context`. Requires the function be accessible.

---

### SHOW FUNCTION STATUS  (15.7.7.21)

```sql
SHOW FUNCTION STATUS
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List stored functions with characteristics.
**Output:** `Db`, `Name`, `Type` (FUNCTION), `Definer`, `Modified`, `Created`, `Security_type`, `Comment`, `character_set_client`, `collation_connection`, `Database Collation`. Also via `INFORMATION_SCHEMA.ROUTINES`.

---

### SHOW PROCEDURE CODE  (15.7.7.29)

```sql
SHOW PROCEDURE CODE proc_name
```

**Purpose:** Show internal instruction list of a stored procedure.
**Notes:** Debug builds only (`--with-debug`). Same row layout as SHOW FUNCTION CODE.

---

### SHOW PROCEDURE STATUS  (15.7.7.30)

```sql
SHOW PROCEDURE STATUS
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** List stored procedures with characteristics.
**Output:** Same column set as SHOW FUNCTION STATUS but `Type` = PROCEDURE. Also via `INFORMATION_SCHEMA.ROUTINES`.

---

## Group 5: Privileges

### SHOW GRANTS  (15.7.7.22)

```sql
SHOW GRANTS [FOR user] [AS {RECIPIENT | GRANTOR} [WITH HIERARCHY]]
```

**Purpose:** Show GRANT statements that recreate a user's privileges.
**Notes:** Without `FOR`, shows current user's grants. `AS RECIPIENT` / `AS GRANTOR` (8.4+) distinguishes received vs granted privileges; `WITH HIERARCHY` includes inherited role privileges. For roles, shows grants to the role.

---

### SHOW PRIVILEGES  (15.7.7.28)

```sql
SHOW PRIVILEGES
```

**Purpose:** List the privilege types the server knows (static privileges).
**Output:** `Privilege`, `Context` (e.g. Server Admin, Databases, Tables, Columns, Functions/Procedures), `Comment`, `Grantable` (8.4). Dynamic privileges registered via `CREATE PRIVILEGE` may also be listed. Does not require privileges beyond connection.

---

## Group 6: Diagnostics

### SHOW ERRORS  (15.7.7.18)

```sql
SHOW ERRORS [LIMIT [offset,] row_count]
SHOW WARNINGS [LIMIT [offset,] row_count]
```

**Purpose:** Show error conditions from the last statement (errors only).
**Output:** `Level`, `Code`, `Message`. Limited by `max_error_count`. Like `SHOW WARNINGS` but filters to `Level='Error'`. Also via `SHOW WARNINGS` and `INFORMATION_SCHEMA.ERRORS`/`WARNINGS`.

---

### SHOW WARNINGS  (15.7.7.42)

```sql
SHOW WARNINGS [LIMIT [offset,] row_count]
```

**Purpose:** Show warnings, errors, and notes from the last statement.
**Output:** `Level` (Note/Warning/Error), `Code`, `Message`. A `Level` of `Error` row may be accompanied by `Message`. `SHOW COUNT(*) WARNINGS` returns just the count. Clears on next non-diagnostic statement. Also via `INFORMATION_SCHEMA.WARNINGS`.

---

### SHOW STATUS  (15.7.7.37)

```sql
SHOW [GLOBAL | SESSION] STATUS
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** Display server status variables (Com_xxx, Uptime, etc.).
**Scope:** `GLOBAL` = server-wide; `SESSION` = current session (default). Requires only connection ability. Also via Performance Schema `status_*` tables and `mysqladmin extended-status`.

---

### SHOW VARIABLES  (15.7.7.41)

```sql
SHOW [GLOBAL | SESSION] VARIABLES
    [LIKE 'pattern' | WHERE expr]
```

**Purpose:** Display system variables (configuration).
**Scope:** `GLOBAL` shows global values; `SESSION` shows session-effective values (default). Some variables are session-only or global-only. Also via `INFORMATION_SCHEMA.GLOBAL_VARIABLES`/`SESSION_VARIABLES` (deprecated) and Performance Schema `variables_*` tables.

---

### SHOW PROCESSLIST  (15.7.7.31)

```sql
SHOW [FULL] PROCESSLIST
```

**Purpose:** List active threads and their current statements.
**Options:** `FULL` shows the entire `Info` statement; otherwise truncated to 100 chars.
**Privilege:** PROCESS sees all threads; otherwise only own threads (anonymous users see none).
**Output:** `Id`, `User`, `Host`, `db`, `Command`, `Time`, `State`, `Info`. The Performance Schema `processlist` table implementation avoids the mutex and is preferred; the INFORMATION_SCHEMA implementation is deprecated. Threads killed via `KILL`.

---

### SHOW PROFILE  (15.7.7.32)

```sql
SHOW PROFILE [types] [FOR QUERY n] [LIMIT [offset,] row_count]

types:
    ALL, BLOCK IO, CONTEXT SWITCHES, CPU, IPC, MEMORY, PAGE FAULTS, SOURCE,
    SWAPS
```

**Purpose:** Detailed resource profiling of a statement (per-stage CPU, IO, etc.).
**Notes:** Deprecated since 5.6.7; the Performance Schema is the replacement. Only available if the `profiling` session variable is ON; requires the query be run in the same session. `FOR QUERY n` selects a stored profile; `SHOW PROFILES` lists them.

---

### SHOW PROFILES  (15.7.7.33)

```sql
SHOW PROFILES
```

**Purpose:** List statements profiled in the current session.
**Output:** `Query_ID`, `Duration`, `Query`. Deprecated together with `SHOW PROFILE`. Empty unless `profiling=ON` in the session.

---

## Group 7: Plugins & Parse

### SHOW PLUGINS  (15.7.7.27)

```sql
SHOW PLUGINS
```

**Purpose:** List installed plugins and components (status, type, library).
**Output:** `Name`, `Status` (ACTIVE/INACTIVE/DISABLED/DELETED), `Type` (STORAGE ENGINE/FTPARSER/DAEMON/...), `Library`, `License`. Also via `INFORMATION_SCHEMA.PLUGINS`. Components installed via `INSTALL COMPONENT` are reflected here.

---

### SHOW PARSE_TREE  (15.7.7.26)

```sql
SHOW PARSE_TREE select_statement
```

**Purpose:** Display the parse tree of a SELECT statement as JSON.
**Notes:** Available only in debug builds or when built with `-DWITH_SHOW_PARSE_TREE`. Intended for testing/development, not production. Output column: `Show_parse_tree` (JSON).

---

## Quick Reference: LIKE vs WHERE

- Statements supporting `LIKE 'pattern'` match a single name column against a shell-style pattern (`%`, `_`).
- Statements supporting `WHERE expr` allow general conditions over any output column (Section 28.8).
- Most metadata SHOWs accept both; a few (SHOW INDEX, SHOW PLUGINS, SHOW REPLICAS, SHOW ENGINE) accept neither or only `WHERE`.
- Diagnostic SHOWs (ERRORS/WARNINGS/PROFILE/PROFILES) use `LIMIT` instead.

## Quick Reference: Privileges

| Statement family | Required privilege |
|------------------|---------------------|
| BINARY LOG STATUS / BINARY LOGS / REPLICA STATUS | REPLICATION CLIENT (or deprecated SUPER) |
| BINLOG EVENTS / RELAYLOG EVENTS / REPLICAS | REPLICATION SLAVE |
| PROCESSLIST (all threads) | PROCESS |
| COLUMNS / INDEX / TRIGGERS (per table) | some privilege on the table |
| STATUS / VARIABLES / PRIVILEGES / ENGINES / PLUGINS | none beyond connection |
| CREATE USER (sensitive fields) | SELECT on mysql.user system table |
