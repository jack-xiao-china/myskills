---
name: ddl-dml
description: MySQL 8.4 SQL Statements - Data Definition Language (DDL) and Data Manipulation Language (DML)
type: reference
---

# MySQL 8.4 DDL and DML Statements Reference

## Table of Contents
- [15.1 Data Definition Statements](#15-1-data-definition-statements)
- [15.2 Data Manipulation Statements](#15-2-data-manipulation-statements)
- [15.3 Transaction Statements](#15-3-transaction-statements)
- [15.4 Prepared Statements](#15-4-prepared-statements)

---

## 15.1 Data Definition Statements

### CREATE DATABASE

```sql
CREATE DATABASE [IF NOT EXISTS] db_name
    [CHARACTER SET charset_name]
    [COLLATE collation_name]
    [ENCRYPTION {'Y' | 'N'}];
```

**Constraints:**
- Requires CREATE privilege
- IF NOT EXISTS: avoids error if database exists
- Default character set: utf8mb4 (MySQL 8.0+)

---

### CREATE TABLE

```sql
CREATE TABLE [IF NOT EXISTS] tbl_name (
    col_name data_type [column_attributes],
    ...
    [table_constraints]
) [table_options] [partition_options];
```

**Column Attributes:**
- `NULL | NOT NULL`: nullable or not
- `DEFAULT default_value`: default value
- `AUTO_INCREMENT`: auto-incrementing integer
- `UNIQUE | PRIMARY KEY`: column constraint
- `COMMENT 'string'`: column comment
- `COLUMN_FORMAT {FIXED|DYNAMIC|DEFAULT}`: for NDB
- `STORAGE {DISK|MEMORY|DEFAULT}`: storage location

**Table Constraints:**
```sql
[CONSTRAINT [name]] PRIMARY KEY (col_list)
[CONSTRAINT [name]] UNIQUE [KEY] (col_list)
[CONSTRAINT [name]] FOREIGN KEY (col_list) REFERENCES ref_tbl (ref_cols)
    [ON DELETE action] [ON UPDATE action]
[CONSTRAINT [name]] CHECK (expr)
```

**Foreign Key Actions:**
- CASCADE: propagate changes
- SET NULL: set referencing columns NULL
- RESTRICT/NO ACTION: reject change (default)
- SET DEFAULT: set to default value

**Table Options:**
```sql
ENGINE = {InnoDB|MyISAM|...}
AUTO_INCREMENT = value
CHARACTER SET = charset_name
COLLATE = collation_name
COMMENT = 'string'
ROW_FORMAT = {DEFAULT|DYNAMIC|FIXED|COMPRESSED|REDUNDANT|COMPACT}
ENCRYPTION = {'Y'|'N'}
TABLESPACE = tablespace_name
```

**Constraints:**
- Maximum columns: 4096 (InnoDB), depends on engine
- Maximum row size: 65,535 bytes (all columns combined)
- Primary key required for certain features
- Foreign keys require same column type on both sides

---

### CREATE INDEX

```sql
CREATE [UNIQUE] INDEX index_name
    ON tbl_name (key_part, ...)
    [index_type] [index_options];

-- Key part
col_name [(length)] [ASC | DESC]
```

**Index Types:**
```sql
USING {BTREE | HASH}  -- BTREE default for most engines
```

**Index Options:**
```sql
COMMENT 'string'
VISIBLE | INVISIBLE  -- MySQL 8.0+
ENGINE_ATTRIBUTE = 'string'  -- MySQL 8.0+
```

**Constraints:**
- Unique index disallows duplicates (except NULLs)
- Prefix index: `col_name(length)` for TEXT/BLOB
- Maximum index length: 3072 bytes (InnoDB)
- Functional index: INDEX ((expr)) supported (MySQL 8.0.13+) — see ddl-dml-extended.md

---

### CREATE VIEW

```sql
CREATE [OR REPLACE] [ALGORITHM = {UNDEFINED|MERGE|TEMPTABLE}]
    VIEW view_name [(col_list)]
    AS select_statement
    [WITH [CASCADED|LOCAL] CHECK OPTION];
```

**Constraints:**
- Requires CREATE VIEW privilege
- CHECK OPTION: enforces row visibility through view
- Updatable views: no aggregate, distinct, subquery in select
- Algorithm affects how view is processed

---

### ALTER TABLE

```sql
ALTER TABLE tbl_name
    [alter_specification, ...]
    [partition_options];
```

**Alter Specifications:**
- `ADD COLUMN col_def [FIRST|AFTER col]`
- `DROP COLUMN col_name`
- `MODIFY COLUMN col_def [FIRST|AFTER col]`
- `CHANGE COLUMN old_name new_name col_def`
- `ADD {INDEX|KEY} [name] (col_list)`
- `DROP {INDEX|KEY} name`
- `ADD CONSTRAINT [name] constraint_def`
- `DROP CONSTRAINT name`
- `ALTER COLUMN col_name {SET DEFAULT val|DROP DEFAULT}`
- `RENAME COLUMN old_name TO new_name`
- `RENAME TO new_tbl_name`
- `ORDER BY col_list` (optimize ordering)
- `CONVERT TO CHARACTER SET charset [COLLATE collation]`
- `ENGINE = engine_name`
- `ROW_FORMAT = format`

**Constraints:**
- Some operations require table rebuild
- Instant ALTER: some changes without rebuild (MySQL 8.0+)
- Foreign key checks may block operations
- Online DDL available for InnoDB

---

### DROP Statements

```sql
DROP DATABASE [IF EXISTS] db_name;
DROP TABLE [IF EXISTS] tbl_name [, tbl_name] ... [RESTRICT | CASCADE];
DROP INDEX index_name ON tbl_name;
DROP VIEW [IF EXISTS] view_name [, view_name] ... [RESTRICT | CASCADE];
```

**Constraints:**
- DROP DATABASE removes all tables
- DROP TABLE with multiple tables: atomic in InnoDB
- RESTRICT/CASCADE: currently ignored, reserved for future

---

### TRUNCATE TABLE

```sql
TRUNCATE [TABLE] tbl_name;
```

**Behavior:**
- Faster than DELETE (no row-by-row)
- Resets AUTO_INCREMENT
- Cannot be rolled back (DDL, not DML)
- Requires DROP privilege

**Constraints:**
- Foreign key references block TRUNCATE
- Does not trigger DELETE triggers

---

## 15.2 Data Manipulation Statements

### SELECT

```sql
SELECT [ALL | DISTINCT | DISTINCTROW]
    select_expr [, select_expr] ...
    [FROM table_references]
    [WHERE where_condition]
    [GROUP BY {col_name | expr | position} [ASC | DESC], ...]
    [HAVING where_condition]
    [ORDER BY {col_name | expr | position} [ASC | DESC], ...]
    [LIMIT {[offset,] row_count | row_count OFFSET offset}]
    [FOR {UPDATE | SHARE} [OF tbl_name] [NOWAIT | SKIP LOCKED] ...]
```

**Table References:**
```sql
tbl_name [[AS] alias] [index_hint]
{LEFT|RIGHT|INNER} JOIN tbl_name ON condition
{LEFT|RIGHT} JOIN tbl_name USING (col_list)
tbl_name, tbl_name (implicit join)
(O SELECT ...) AS derived_table alias
LATERAL derived_table  -- MySQL 8.0.14+
```

**Index Hints:**
```sql
USE INDEX [FOR {JOIN|ORDER BY|GROUP BY}] (index_list)
FORCE INDEX ...
IGNORE INDEX ...
```

**Constraints:**
- Maximum JOIN size: depends on max_join_size
- Subquery limitations: correlation depth, etc.
- DISTINCT applies to entire row
- ORDER BY with LIMIT: optimizations may differ

---

### INSERT

```sql
INSERT [LOW_PRIORITY | DELAYED | HIGH_PRIORITY] [IGNORE]
    [INTO] tbl_name [(col_list)]
    VALUES (val_list) [, (val_list)] ...
    [ON DUPLICATE KEY UPDATE col=val, ...];

INSERT [LOW_PRIORITY | IGNORE] [INTO] tbl_name
    SET col=val, col=val, ...
    [ON DUPLICATE KEY UPDATE ...];

INSERT [LOW_PRIORITY | IGNORE] [INTO] tbl_name [(col_list)]
    SELECT ... FROM ...
    [ON DUPLICATE KEY UPDATE ...];
```

**Options:**
- LOW_PRIORITY: wait until no reads (MyISAM)
- DELAYED: deprecated, queued for later insert
- HIGH_PRIORITY: override low priority reads
- IGNORE: ignore duplicate key errors, convert to warnings

**ON DUPLICATE KEY UPDATE:**
- Updates existing row if unique constraint violated
- VALUES(col_name) refers to proposed insert value

**Constraints:**
- Maximum insert rows: depends on max_allowed_packet
- Requires INSERT privilege
- NOT NULL columns without DEFAULT must have value
- Auto-increment: specify NULL or 0 for auto value

---

### UPDATE

```sql
UPDATE [LOW_PRIORITY] [IGNORE] tbl_reference
    SET col=val [, col=val] ...
    [WHERE where_condition]
    [ORDER BY ...]
    [LIMIT row_count];
```

**Multiple Table Update:**
```sql
UPDATE tbl_references
    SET col=val [, col=val] ...
    [WHERE where_condition];
```

**Constraints:**
- Without WHERE: updates all rows
- ORDER BY + LIMIT: update specific rows
- Requires UPDATE privilege
- Safe updates mode: requires key in WHERE or LIMIT

---

### DELETE

```sql
DELETE [LOW_PRIORITY] [QUICK] [IGNORE] FROM tbl_name
    [WHERE where_condition]
    [ORDER BY ...]
    [LIMIT row_count];
```

**Multiple Table Delete:**
```sql
DELETE tbl_name [, tbl_name] ... FROM tbl_references
    [WHERE where_condition];

DELETE FROM tbl_name [, tbl_name] ... USING tbl_references
    [WHERE where_condition];
```

**Constraints:**
- Without WHERE: deletes all rows
- Cannot delete from table referenced in subquery
- Requires DELETE privilege
- Triggers fire for each deleted row

---

### REPLACE

```sql
REPLACE [LOW_PRIORITY | DELAYED]
    [INTO] tbl_name [(col_list)]
    VALUES (val_list) [, (val_list)] ...;

REPLACE [INTO] tbl_name SET col=val, ...;
REPLACE [INTO] tbl_name SELECT ...;
```

**Behavior:**
- If row exists (unique match): DELETE then INSERT
- If row doesn't exist: INSERT
- Requires both INSERT and DELETE privileges

**Constraints:**
- Triggers: INSERT trigger fires if new row, DELETE+INSERT if existing
- Does not preserve auto-increment ID on replace

---

### WITH (Common Table Expressions)

```sql
WITH cte_name [(col_list)] AS (subquery)
    [, cte_name AS (subquery)] ...
SELECT ... FROM cte_name ...;

-- Recursive CTE
WITH RECURSIVE cte_name AS (
    initial_query
    UNION [ALL] recursive_query
)
SELECT ... FROM cte_name;
```

**Constraints:**
- Recursive CTE requires termination condition
- Can reference CTE multiple times
- Cannot use in subquery referencing outer table (non-recursive)

---

## 15.3 Transaction Statements

### START TRANSACTION / BEGIN

```sql
START TRANSACTION [WITH CONSISTENT SNAPSHOT]
    [READ WRITE | READ ONLY];

BEGIN [WORK];  -- Alias for START TRANSACTION
```

**WITH CONSISTENT SNAPSHOT:** Read view established at start
**READ ONLY:** Transaction cannot modify data

---

### COMMIT / ROLLBACK

```sql
COMMIT [WORK] [AND [NO] CHAIN] [[NO] RELEASE];
ROLLBACK [WORK] [AND [NO] CHAIN] [[NO] RELEASE];
ROLLBACK [WORK] TO [SAVEPOINT] savepoint_name;
```

**CHAIN:** Start new transaction immediately after
**RELEASE:** Disconnect after transaction

---

### SAVEPOINT

```sql
SAVEPOINT savepoint_name;
RELEASE SAVEPOINT savepoint_name;
```

**Constraints:**
- ROLLBACK TO SAVEPOINT: rollback to savepoint, keep transaction
- RELEASE SAVEPOINT: remove savepoint, cannot rollback to it

---

### SET TRANSACTION

```sql
SET [GLOBAL | SESSION] TRANSACTION
    {ISOLATION LEVEL level | access_mode | ...};

-- Isolation levels
READ UNCOMMITTED
READ COMMITTED
REPEATABLE READ  -- InnoDB default
SERIALIZABLE

-- Access modes
READ WRITE
READ ONLY
```

---

### LOCK TABLES / UNLOCK TABLES

```sql
LOCK TABLES tbl_name [AS alias] lock_type [, tbl_name lock_type] ...
    [WAIT n | NOWAIT];

UNLOCK TABLES;
```

**Lock Types:**
- READ: shared lock, others can read
- READ LOCAL: read without blocking inserts (MyISAM)
- WRITE: exclusive lock
- WRITE LOW_PRIORITY: deprecated

**Constraints:**
- Requires LOCK TABLES privilege
- Session can only access locked tables
- InnoDB: use SELECT ... FOR UPDATE instead

---

### SELECT ... FOR UPDATE / FOR SHARE

```sql
SELECT ... FOR UPDATE [NOWAIT | SKIP LOCKED] [OF tbl_name];
SELECT ... FOR SHARE [NOWAIT | SKIP LOCKED] [OF tbl_name];
SELECT ... LOCK IN SHARE MODE;  -- Deprecated, equivalent to FOR SHARE
```

**Options:**
- NOWAIT: return error if row locked
- SKIP LOCKED: skip locked rows

---

## 15.4 Prepared Statements

### PREPARE

```sql
PREPARE stmt_name FROM 'SQL_string';
PREPARE stmt_name FROM @user_var;
```

**Constraints:**
- SQL string cannot be multiple statements
- Parameters: ? placeholder (cannot be used for identifiers)
- Maximum prepared statements: depends on max_prepared_stmt_count

---

### EXECUTE

```sql
EXECUTE stmt_name [USING @var1, @var2, ...];
EXECUTE stmt_name USING @var_name;  -- With variable list
```

---

### DEALLOCATE PREPARE

```sql
DEALLOCATE PREPARE stmt_name;
DROP PREPARE stmt_name;  -- Alias
```

**Constraints:**
- Prepared statement scope: session only
- Automatically deallocated on session close
- Changes to tables invalidate prepared statement metadata