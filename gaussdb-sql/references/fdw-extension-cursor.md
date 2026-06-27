---
name: gaussdb-fdw-extension-cursor
description: GaussDB/openGauss FDW, extension, cursor, prepared-statement, and DATABASE LINK syntax reference (CREATE/ALTER/DROP FOREIGN DATA WRAPPER/SERVER/FOREIGN TABLE/USER MAPPING, CREATE/ALTER/DROP EXTENSION, DECLARE/FETCH/MOVE/CLOSE, PREPARE/EXECUTE/DEALLOCATE, CREATE/ALTER/DROP DATABASE LINK)
type: reference
---

# GaussDB FDW, Extension, Cursor & Prepared-Statement Syntax Reference

Source: GaussDB SQL Reference Guide V2.0-8.x, sections 7.12.7.6 (ALTER DATABASE LINK), 7.12.7.10 (ALTER EXTENSION), 7.12.7.11 (ALTER FOREIGN DATA WRAPPER), 7.12.7.12 (ALTER FOREIGN TABLE), 7.12.7.30 (ALTER SERVER), 7.12.7.42 (ALTER USER MAPPING), 7.12.9.4 (CLOSE), 7.12.9.17 (CREATE DATABASE LINK), 7.12.9.20 (CREATE EXTENSION), 7.12.9.21 (CREATE FOREIGN DATA WRAPPER), 7.12.9.22 (CREATE FOREIGN TABLE), 7.12.9.45 (CREATE SERVER), 7.12.9.57 (CREATE USER MAPPING), 7.12.10.1 (DEALLOCATE), 7.12.10.2 (DECLARE), 7.12.10.11 (DROP DATABASE LINK), 7.12.10.14 (DROP EXTENSION), 7.12.10.15 (DROP FOREIGN DATA WRAPPER), 7.12.10.16 (DROP FOREIGN TABLE), 7.12.10.38 (DROP SERVER), 7.12.10.46 (DROP USER MAPPING), 7.12.11.1 (EXECUTE), 7.12.12.1 (FETCH), 7.12.16.3 (MOVE), 7.12.17.2 (PREPARE).

## GaussDB-Specific Notes (read first)

- **Built-in FDWs**: GaussDB ships `dist_fdw` (distributed), `log_fdw` (log access), and `file_fdw` (file access). General-purpose `postgres_fdw` is not part of the documented built-in set in the V2.0-8.x guide.
- **Cursor inside a transaction**: `DECLARE ... CURSOR WITH HOLD` requires a transaction block for the hold behavior; `WITHOUT HOLD` (default) cursors are closed at commit. GaussDB also supports the SQL-standard `CURSOR cursor_name FOR query` shorthand (used in the FETCH/MOVE examples).
- **`MOVE`**: identical direction syntax to `FETCH`, but repositions the cursor without returning rows.
- **Prepared statements are session-scoped**: `PREPARE name (...) AS statement` registers a plan named `name`, unique within the session; `EXECUTE name(...)` runs it; `DEALLOCATE` removes it. Plans do not survive session end.
- **`EXECUTE IMMEDIATE`**: a separate procedural-SQL statement (in PL/pgSQL blocks) for running dynamic SQL that returns no result set (DDL, `INSERT`, `UPDATE`, `DELETE`). Do not confuse it with the SQL-level `EXECUTE name` for prepared statements.
- **DATABASE LINK (dblink)**: a GaussDB-specific feature for cross-database access over a libpq connection. `PUBLIC` dblinks are visible to all users; non-public dblinks are private to the creator. Requires `SYSADMIN` to create/alter/drop a `PUBLIC` link.
- **`IMPORT FOREIGN SCHEMA`**: **not documented** in the GaussDB V2.0-8.x SQL reference guide. It is not part of the supported FDW statement set — do not assume it is available. (If a future extension adds it, it would follow the openGauss/PostgreSQL form documented below under its own heading.)

## CREATE FOREIGN DATA WRAPPER

```sql
CREATE FOREIGN DATA WRAPPER name
    [ HANDLER handler_function | NO HANDLER ]
    [ VALIDATOR validator_function | NO VALIDATOR ]
    [ OPTIONS ( option 'value' [, ...] ) ];
```

**Parameters:**
- `name` — FDW name (max 63 bytes).
- `HANDLER handler_function` — a function returning `fdw_handler`; required for the FDW to be usable for data access.
- `VALIDATOR validator_function` — validates options passed to the FDW/server/table.
- `OPTIONS ( option 'value' [, ...] )` — FDW-level options.

**Constraints:** an FDW without a handler can only be used as a container for servers, not for foreign-table scans.

**Example:**
```sql
CREATE FOREIGN DATA WRAPPER dummy;
CREATE FOREIGN DATA WRAPPER file HANDLER file_fdw_handler;
CREATE FOREIGN DATA WRAPPER mywrapper OPTIONS (debug 'true');
```

## ALTER FOREIGN DATA WRAPPER

```sql
ALTER FOREIGN DATA WRAPPER name
    [ HANDLER handler_function | NO HANDLER ]
    [ VALIDATOR validator_function | NO VALIDATOR ]
    [ OPTIONS ( [ ADD | SET | DROP ] option ['value'] [, ...] ) ];
```

**Parameters:** `name`; `HANDLER`/`NO HANDLER`; `VALIDATOR`/`NO VALIDATOR`; `OPTIONS` with `ADD` (default)/`SET`/`DROP`.

**Example:**
```sql
CREATE FOREIGN DATA WRAPPER dbi OPTIONS (bar 'true');
ALTER FOREIGN DATA WRAPPER dbi OPTIONS (ADD foo '1', DROP 'bar');
ALTER FOREIGN DATA WRAPPER dbi VALIDATOR file_fdw_validator;
ALTER FOREIGN DATA WRAPPER dbi HANDLER file_fdw_handler;
```

## DROP FOREIGN DATA WRAPPER

```sql
DROP FOREIGN DATA WRAPPER [ IF EXISTS ] name [ CASCADE | RESTRICT ];
```

**Parameters:** `IF EXISTS`; `name`; `CASCADE` (drop dependent servers/foreign tables) / `RESTRICT` (default, refuse if dependents exist).

**Example:**
```sql
DROP FOREIGN DATA WRAPPER dbi;
```

## CREATE SERVER

```sql
CREATE SERVER server_name
    FOREIGN DATA WRAPPER fdw_name
    [ OPTIONS ( option_name 'value' [, ...] ) ];
```

**Parameters:**
- `server_name` — max 63 bytes.
- `fdw_name` — an existing FDW (`dist_fdw`, `log_fdw`, `file_fdw`).
- `OPTIONS` — server-level options. For `dist_fdw`/`log_fdw`: `address`, `dbname`, `username`, `password`, etc. Common cost options: `fdw_startup_cost` (default 100), `fdw_tuple_cost` (default 0.01).

**Example:**
```sql
CREATE SERVER my_server FOREIGN DATA WRAPPER file_fdw;
CREATE SERVER server_remote FOREIGN DATA WRAPPER log_fdw OPTIONS
    (address '10.146.187.231:8000,10.180.157.130:8000',
     dbname 'test', username 'test', password '********');
```

## ALTER SERVER

```sql
-- Modify version / options
ALTER SERVER server_name [ VERSION 'new_version' ]
    [ OPTIONS ( { [ ADD | SET | DROP ] option ['value'] } [, ...] ) ];

-- Change owner
ALTER SERVER server_name OWNER TO new_owner;

-- Rename
ALTER SERVER server_name RENAME TO new_name;
```

**Parameters:** `server_name`; `new_version`; `OPTIONS` with `ADD`(default)/`SET`/`DROP`; `new_owner`; `new_name`.

**Example:**
```sql
CREATE SERVER my_server FOREIGN DATA WRAPPER log_fdw;
ALTER SERVER my_server RENAME TO my_server_1;
CREATE USER jack PASSWORD '********';
ALTER SERVER my_server_1 OWNER TO jack;
ALTER SERVER my_server_1 OPTIONS(ADD dbname 'test', dbuser 'test_user');
ALTER SERVER my_server_1 OPTIONS (SET dbname 'db_test');
ALTER SERVER my_server_1 OPTIONS (DROP dbname);
```

## DROP SERVER

```sql
DROP SERVER [ IF EXISTS ] server_name [ CASCADE | RESTRICT ];
```

**Parameters:** `IF EXISTS`; `server_name`; `CASCADE` / `RESTRICT` (default).

**Example:**
```sql
CREATE SERVER my_server FOREIGN DATA WRAPPER log_fdw;
DROP SERVER my_server;
```

## CREATE FOREIGN TABLE

```sql
CREATE FOREIGN TABLE [ IF NOT EXISTS ] table_name ( [
    column_name type_name
        [ OPTIONS ( { option 'value' } [, ...] ) ]
        [ COLLATE collation ]
        [ column_constraint [ ... ] ]
    [, ...]
] )
SERVER server_name
[ OPTIONS ( { option 'value' } [, ...] ) ];

column_constraint:
    [ CONSTRAINT constraint_name ]
    { NOT NULL | NULL | DEFAULT default_expr }
```

**Parameters:**
- `IF NOT EXISTS` — notice instead of error if the table exists.
- `table_name` / `column_name` / `type_name` — names and column types.
- `COLLATE collation` — per-column collation.
- `SERVER server_name` — the server the foreign table reads from.
- `OPTIONS` — table- and column-level options. For `file_fdw`: `filename`, `format`, `header`, `delimiter`, `quote`, `escape`, `null`, `encoding`, `force_not_null`.

**Constraints:**
- Foreign-table column constraints are limited to `NOT NULL`, `NULL`, and `DEFAULT` — no `CHECK`/`UNIQUE`/`PRIMARY KEY`/`FOREIGN KEY`.
- `DEFAULT` on a foreign table is not enforced by the remote source; it is applied on write where supported.

**Example:**
```sql
CREATE SERVER my_server FOREIGN DATA WRAPPER log_fdw;
CREATE FOREIGN TABLE foreign_tbl (col1 text) SERVER my_server OPTIONS (logtype 'gs_log');
-- file_fdw example:
CREATE SERVER file_srv FOREIGN DATA WRAPPER file_fdw;
CREATE FOREIGN TABLE csv_tbl (a int, b text) SERVER file_srv
    OPTIONS (filename '/tmp/data.csv', format 'csv', header 'true', delimiter ',');
```

## ALTER FOREIGN TABLE

```sql
-- Modify table options
ALTER FOREIGN TABLE [ IF EXISTS ] table_name
    OPTIONS ( { [ ADD | SET | DROP ] option ['value'] } [, ...] );

-- Modify column options
ALTER FOREIGN TABLE [ IF EXISTS ] table_name
    ALTER column_name OPTIONS ( ... );
```

**Parameters:** `table_name`; `option` with `ADD`(default)/`SET`/`DROP`; `value`; `column_name`.

**Example:**
```sql
CREATE FOREIGN TABLE foreign_tbl (col1 text) SERVER my_server OPTIONS (logtype 'gs_log');
ALTER FOREIGN TABLE foreign_tbl OPTIONS (ADD latest_files '2');
ALTER FOREIGN TABLE foreign_tbl OPTIONS ( SET latest_files '5');
ALTER FOREIGN TABLE foreign_tbl OPTIONS ( DROP latest_files);
```

## DROP FOREIGN TABLE

```sql
DROP FOREIGN TABLE [ IF EXISTS ] table_name [, ...] [ CASCADE | RESTRICT ];
```

**Constraints:** dropping a foreign table also removes its dependent objects.

**Example:**
```sql
DROP FOREIGN TABLE IF EXISTS foreign_tbl;
```

## CREATE USER MAPPING

```sql
CREATE USER MAPPING FOR { user_name | USER | CURRENT_USER | PUBLIC }
    SERVER server_name
    [ OPTIONS ( option 'value' [, ...] ) ];
```

**Parameters:**
- `user_name` / `USER` / `CURRENT_USER` / `PUBLIC` — the local user being mapped.
- `server_name` — the target server.
- `OPTIONS` — typically `user` and `password` for the remote authentication.

**Example:**
```sql
CREATE ROLE bob PASSWORD '********';
CREATE SERVER my_server FOREIGN DATA WRAPPER log_fdw;
CREATE USER MAPPING FOR bob SERVER my_server OPTIONS (user 'bob', password '********');
```

## ALTER USER MAPPING

```sql
ALTER USER MAPPING FOR { user_name | USER | CURRENT_USER | PUBLIC }
    SERVER server_name
    OPTIONS ( [ ADD | SET | DROP ] option ['value'] [, ...] );
```

**Parameters:** `OPTIONS` with `ADD`(default)/`SET`/`DROP`.

**Example:**
```sql
ALTER USER MAPPING FOR bob SERVER my_server OPTIONS (SET password '********');
```

## DROP USER MAPPING

```sql
DROP USER MAPPING [ IF EXISTS ]
    FOR { user_name | USER | CURRENT_USER | PUBLIC } SERVER server_name;
```

**Example:**
```sql
DROP USER MAPPING FOR bob SERVER my_server;
```

## IMPORT FOREIGN SCHEMA

```sql
-- PostgreSQL/openGauss standard form (NOT documented in GaussDB V2.0-8.x guide)
IMPORT FOREIGN SCHEMA remote_schema
    [ { LIMIT TO | EXCEPT } ( table_name [, ...] ) ]
    FROM SERVER server_name
    INTO local_schema
    [ OPTIONS ( option 'value' [, ...] ) ];
```

**Constraints:**
- **Not documented** in the GaussDB SQL Reference Guide V2.0-8.x. Do not assume availability — verify against the target GaussDB build before using. If unsupported, manually create foreign tables with `CREATE FOREIGN TABLE`.

## CREATE EXTENSION

```sql
CREATE EXTENSION [ IF NOT EXISTS ] extension_name
    [ WITH ]
    [ SCHEMA schema_name ]
    [ VERSION version ]
    [ FROM old_version ];
```

**Parameters:**
- `IF NOT EXISTS` — notice instead of error if the extension already exists.
- `extension_name` — must match a control file installed in the extension directory.
- `SCHEMA schema_name` — schema for the extension's objects (default `public`).
- `VERSION version` — version to install (default the control-file default).
- `FROM old_version` — upgrade-from a pre-1.0 "old style" extension.

**Constraints:**
- The extension's control file and script must be installed in the share extension directory; otherwise `CREATE EXTENSION` fails.
- `SUPERUSER` (or `SYSADMIN`) is typically required to install an extension that creates untrusted objects.

**Example:**
```sql
CREATE EXTENSION IF NOT EXISTS hstore SCHEMA public;
```

## ALTER EXTENSION

```sql
-- Update version
ALTER EXTENSION name UPDATE [ TO new_version ];

-- Change schema
ALTER EXTENSION name SET SCHEMA new_schema;

-- Add / drop a member object
ALTER EXTENSION name { ADD | DROP } member_object;

member_object:
    { AGGREGATE agg_name ( agg_type [, ...] )
    | CAST ( source_type AS target_type )
    | COLLATION object_name
    | CONVERSION object_name
    | DOMAIN object_name
    | EVENT TRIGGER object_name
    | FOREIGN DATA WRAPPER object_name
    | FOREIGN TABLE object_name
    | FUNCTION function_name ( [ [ argname ] [ argmode ] argtype [, ...] ] )
    | MATERIALIZED VIEW object_name
    | OPERATOR operator_name ( left_type, right_type )
    | OPERATOR CLASS object_name USING index_method
    | OPERATOR FAMILY object_name USING index_method
    | [ PROCEDURAL ] LANGUAGE object_name
    | SCHEMA object_name
    | SEQUENCE object_name
    | SERVER object_name
    | TABLE object_name
    | TEXT SEARCH CONFIGURATION object_name
    | TEXT SEARCH DICTIONARY object_name
    | TEXT SEARCH PARSER object_name
    | TEXT SEARCH TEMPLATE object_name
    | TYPE object_name
    | VIEW object_name }
```

**Parameters:**
- `name` — existing extension.
- `new_version` — target version (must be listed in the control file).
- `new_schema` — schema to relocate the extension's objects into.
- `member_object` — the object to attach/detach; `argmode` ∈ {`IN`,`OUT`,`INOUT`,`VARIADIC`}.

**Example:**
```sql
ALTER EXTENSION hstore UPDATE TO '1.4';
ALTER EXTENSION hstore ADD FUNCTION my_func(text);
ALTER EXTENSION hstore SET SCHEMA utils;
```

## DROP EXTENSION

```sql
DROP EXTENSION [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ];
```

**Parameters:** `IF EXISTS`; `name`; `CASCADE` (drop dependent objects) / `RESTRICT` (default, refuse if dependents exist).

**Example:**
```sql
DROP EXTENSION IF EXISTS hstore;
```

## CREATE DATABASE LINK

```sql
CREATE [ PUBLIC ] DATABASE LINK dblink
    [ CONNECT TO { CURRENT_USER | 'user' IDENTIFIED BY 'password' } ]
    [ USING ( option 'value' [, ...] ) ];

option:
    { HOST | PORT | DBNAME | FETCH_SIZE }
```

**Parameters:**
- `PUBLIC` — make the link visible to all users (requires `SYSADMIN`); omit for a private link.
- `dblink` — link name.
- `CURRENT_USER` — forward the current session user's identity.
- `'user' IDENTIFIED BY 'password'` — explicit remote credentials.
- `USING` options: `host`, `port` (default 5432), `dbname`, `fetch_size` (0–2147483647, default 100).

**Constraints:**
- Creating/altering/dropping a `PUBLIC` link requires `SYSADMIN`.
- A non-public link is private to its creator.

**Example:**
```sql
CREATE USER user1 WITH SYSADMIN PASSWORD '********';
SET ROLE user1 PASSWORD '********';
CREATE DATABASE LINK private_dblink CONNECT TO 'user1' IDENTIFIED BY '********'
    USING (host '192.168.11.11', port '54399', dbname 'db01');
DROP DATABASE LINK private_dblink;
CREATE PUBLIC DATABASE LINK public_dblink CONNECT TO 'user1' IDENTIFIED BY '********'
    USING (host '192.168.11.11', port '54399', dbname 'db01');
DROP PUBLIC DATABASE LINK public_dblink;
RESET ROLE;
DROP USER user1;
```

## ALTER DATABASE LINK

```sql
ALTER [ PUBLIC ] DATABASE LINK dblink_name
    [ CONNECT TO 'user_name' IDENTIFIED BY 'password' ];
```

**Parameters:** `dblink_name`; `user_name`; `password`; `PUBLIC` (requires `SYSADMIN`).

**Constraints:** can only change the remote connection credentials; the `USING` options are fixed at creation.

**Example:**
```sql
ALTER PUBLIC DATABASE LINK public_dblink CONNECT TO 'user2' IDENTIFIED BY '********';
```

## DROP DATABASE LINK

```sql
DROP [ PUBLIC ] DATABASE LINK [ IF EXISTS ] dblink_name;
```

**Parameters:** `IF EXISTS`; `dblink_name`; `PUBLIC` (requires `SYSADMIN`).

**Example:**
```sql
DROP DATABASE LINK private_dblink;
DROP PUBLIC DATABASE LINK public_dblink;
```

## DECLARE

```sql
-- Define a cursor
DECLARE cursor_name [ BINARY ] [ NO SCROLL ]
    CURSOR [ { WITH | WITHOUT } HOLD ] FOR query;

-- (PL/pgSQL block form, not the SQL cursor form)
[ DECLARE declare_statements ]
BEGIN
    execution_statements
END;
/
```

**Parameters:**
- `cursor_name` — cursor identifier.
- `BINARY` — return data in binary form.
- `NO SCROLL` — cursor can only move forward.
- `WITH HOLD` / `WITHOUT HOLD` (default) — whether the cursor survives the committing transaction.
- `query` — a `SELECT` or `VALUES` query.

**Constraints:**
- `WITH HOLD` cursors must be declared inside a transaction block for the hold behavior to apply at commit.
- GaussDB also accepts the shorthand `CURSOR cursor_name FOR query` (see FETCH examples).

**Example:**
```sql
START TRANSACTION;
CURSOR cursor1 FOR SELECT * FROM test ORDER BY 1;
FETCH FORWARD 3 FROM cursor1;
CLOSE cursor1;
END;
```

## FETCH

```sql
FETCH [ direction { FROM | IN } ] cursor_name;

direction:
    NEXT
  | PRIOR
  | FIRST
  | LAST
  | ABSOLUTE count
  | RELATIVE count
  | count
  | ALL
  | FORWARD
  | FORWARD count
  | FORWARD ALL
  | BACKWARD
  | BACKWARD count
  | BACKWARD ALL
```

**Parameters:**
- `direction` — `NEXT` (default), `PRIOR`, `FIRST`, `LAST`, `ABSOLUTE count`, `RELATIVE count`, `count`, `ALL`, `FORWARD`, `FORWARD count`, `FORWARD ALL`, `BACKWARD`, `BACKWARD count`, `BACKWARD ALL`.
- `cursor_name` — the cursor to fetch from (`FROM`/`IN` optional).

**Constraints:**
- `FETCH` from a `NO SCROLL` cursor supports forward directions only.
- `ABSOLUTE 0` positions before the first row; negative counts count from the end.

**Example:**
```sql
CREATE TABLE test(c1 int, c2 int);
INSERT INTO test VALUES (generate_series(1,20), generate_series(1,20));
START TRANSACTION;
CURSOR cursor1 FOR SELECT * FROM test ORDER BY 1;
FETCH FORWARD 3 FROM cursor1;   -- returns rows 1,2,3
CLOSE cursor1;
END;
DROP TABLE test;
```

## MOVE

```sql
MOVE [ direction [ FROM | IN ] ] cursor_name;

-- direction: same enumeration as FETCH
```

**Parameters:** identical direction set to `FETCH`.

**Constraints:**
- `MOVE` repositions the cursor without returning rows (returns a `MOVE n` row-count tag).
- Requires a scrollable cursor for backward/absolute moves.

**Example:**
```sql
CREATE TABLE tbl_test(c1 int);
INSERT INTO tbl_test VALUES (generate_series(1,20));
BEGIN;
CURSOR cursor1 FOR SELECT * FROM tbl_test ORDER BY 1;
MOVE FORWARD 5 FROM cursor1;    -- MOVE 5, cursor now at row 5
FETCH FORWARD 2 FROM cursor1;   -- returns rows 6,7
CLOSE cursor1;
END;
DROP TABLE tbl_test;
```

## CLOSE

```sql
CLOSE { cursor_name | ALL };
```

**Parameters:**
- `cursor_name` — close one cursor.
- `ALL` — close all cursors held by this session.

**Constraints:**
- `CLOSE` releases the cursor and frees server-side resources.
- Closing also happens implicitly when the client disconnects or the transaction ends (for `WITHOUT HOLD` cursors).

**Example:**
```sql
CLOSE cursor1;
CLOSE ALL;
```

## PREPARE

```sql
PREPARE name [ ( data_type [, ...] ) ] AS statement;
```

**Parameters:**
- `name` — prepared-statement name, unique within the session.
- `data_type` — parameter types (referenced in `statement` as `$1`, `$2`, ...).
- `statement` — any `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE INTO`, or `VALUES`.

**Constraints:**
- A prepared statement exists only for the duration of the session.
- Parameter types may be omitted if they can be inferred from `statement`.
- The `statement` is parsed and planned once; subsequent `EXECUTE`s reuse the plan (parameter values can change selectivity, so the plan may be replanned).

**Example:**
```sql
PREPARE insert_reason(int, varchar(10), varchar(10)) AS
    INSERT INTO reason VALUES($1, $2, $3);
PREPARE q1 AS SELECT get_format($1, 'usa');
```

## EXECUTE

```sql
EXECUTE name [ ( parameter [, ...] ) ];
```

**Parameters:**
- `name` — a previously-prepared statement.
- `parameter` — values for `$1`, `$2`, ... in the prepared statement.

**Constraints:**
- `EXECUTE` runs the prepared statement; the result set is returned as for the underlying query.
- Cannot be used to execute DDL — use `EXECUTE IMMEDIATE` inside a PL/pgSQL block for dynamic DDL.

**Example:**
```sql
CREATE TABLE reason (CD_DEMO_SK int NOT NULL, CD_GENDER varchar(10), CD_MARITAL_STATUS varchar(10));
PREPARE insert_reason(int, varchar(10), varchar(10)) AS INSERT INTO reason VALUES($1,$2,$3);
EXECUTE insert_reason(52, 'AAAAAAAADD', 'reason 52');
SELECT * FROM reason;
DROP TABLE reason;
```

## DEALLOCATE

```sql
DEALLOCATE [ PREPARE ] { name | ALL };
```

**Parameters:**
- `name` — the prepared statement to remove.
- `ALL` — remove every prepared statement in the session.

**Constraints:** deallocating an unknown name raises an error; use `DEALLOCATE ALL` to clear the session's prepared-statement cache safely.

**Example:**
```sql
PREPARE q1 AS SELECT 1 AS a;
PREPARE q2 AS SELECT 1 AS a;
SELECT name, statement, parameter_types FROM pg_prepared_statements;
DEALLOCATE q2;
DEALLOCATE ALL;
```

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\gaussdb-sql-guide-2026.md`
- 7.12.7.6  ALTER DATABASE LINK
- 7.12.7.10 ALTER EXTENSION
- 7.12.7.11 ALTER FOREIGN DATA WRAPPER
- 7.12.7.12 ALTER FOREIGN TABLE
- 7.12.7.30 ALTER SERVER
- 7.12.7.42 ALTER USER MAPPING
- 7.12.9.4  CLOSE
- 7.12.9.17 CREATE DATABASE LINK
- 7.12.9.20 CREATE EXTENSION
- 7.12.9.21 CREATE FOREIGN DATA WRAPPER
- 7.12.9.22 CREATE FOREIGN TABLE
- 7.12.9.45 CREATE SERVER
- 7.12.9.57 CREATE USER MAPPING
- 7.12.10.1 DEALLOCATE
- 7.12.10.2 DECLARE
- 7.12.10.11 DROP DATABASE LINK
- 7.12.10.14 DROP EXTENSION
- 7.12.10.15 DROP FOREIGN DATA WRAPPER
- 7.12.10.16 DROP FOREIGN TABLE
- 7.12.10.38 DROP SERVER
- 7.12.10.46 DROP USER MAPPING
- 7.12.11.1 EXECUTE
- 7.12.12.1 FETCH
- 7.12.16.3 MOVE
- 7.12.17.2 PREPARE
