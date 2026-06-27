# Foreign Data Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-<command>.html

---

## CREATE FOREIGN DATA WRAPPER

**Purpose**: Define a new foreign-data wrapper

### Synopsis
```sql
CREATE FOREIGN DATA WRAPPER name
    [ HANDLER handler_function | NO HANDLER ]
    [ VALIDATOR validator_function | NO VALIDATOR ]
    [ OPTIONS ( option 'value' [, ... ] ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the foreign-data wrapper; must be unique within the database |
| `HANDLER handler_function` | Previously registered function retrieving execution functions for foreign tables; no args, return type `fdw_handler` |
| `NO HANDLER` | Wrapper has no handler function; foreign tables can only be declared, not accessed |
| `VALIDATOR validator_function` | Function checking generic options of the FDW and dependent servers/user mappings/foreign tables; signature `(text[], oid)` |
| `NO VALIDATOR` | Wrapper has no validator; options not checked at creation time |
| `OPTIONS ( option 'value' [, ...] )` | FDW-specific options, validated by the validator function; option names must be unique |

### Key Constraints
- Only **superusers** can create foreign-data wrappers; the creator becomes its owner.
- The handler function must take no arguments and return `fdw_handler`.
- The validator function must take two arguments (`text[]` option array, `oid` catalog OID) and report invalid options via `ereport(ERROR)`; its return type is ignored.
- If no validator (or `NO VALIDATOR`), options are not checked at creation time; invalid options may be ignored or rejected at run time depending on the FDW implementation.
- FDW name must be unique within the database.
- Conforms to ISO/IEC 9075-9 (SQL/MED); `HANDLER`/`VALIDATOR` clauses are PostgreSQL extensions; standard `LIBRARY`/`LANGUAGE` clauses are not implemented.

### Examples
```sql
-- A useless foreign-data wrapper
CREATE FOREIGN DATA WRAPPER dummy;

-- FDW with a handler function
CREATE FOREIGN DATA WRAPPER file HANDLER file_fdw_handler;

-- FDW with options
CREATE FOREIGN DATA WRAPPER mywrapper
    OPTIONS (debug 'true');
```

---

## ALTER FOREIGN DATA WRAPPER

**Purpose**: Change the definition of a foreign-data wrapper

### Synopsis
```sql
ALTER FOREIGN DATA WRAPPER name
    [ HANDLER handler_function | NO HANDLER ]
    [ VALIDATOR validator_function | NO VALIDATOR ]
    [ OPTIONS ( [ ADD | SET | DROP ] option ['value'] [, ... ]) ]

ALTER FOREIGN DATA WRAPPER name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }

ALTER FOREIGN DATA WRAPPER name RENAME TO new_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of an existing foreign-data wrapper |
| `HANDLER`/`NO HANDLER` | Set or remove the handler function; tables using an FDW with no handler cannot be accessed |
| `VALIDATOR`/`NO VALIDATOR` | Set or remove the validator function |
| `OPTIONS ( ADD \| SET \| DROP )` | Change FDW options; `ADD` assumed if no action specified; names must be unique |
| `new_owner` | New owner (superuser only — only superusers can own FDWs) |
| `new_name` | New name for the foreign-data wrapper |

### Key Constraints
- Only **superusers** can alter foreign-data wrappers; only superusers can own them.
- At least one clause is required in the first form.
- Changing the validator does **not** re-check pre-existing options of the FDW or its dependent servers/user mappings/foreign tables — the user must ensure they are valid. Only options specified in this ALTER command are checked against the new validator.
- Option names/values are validated using the FDW's validator function, if any.
- `HANDLER`, `VALIDATOR`, `OWNER TO`, and `RENAME` clauses are PostgreSQL extensions to SQL/MED.

### Examples
```sql
-- Add option foo, drop bar
ALTER FOREIGN DATA WRAPPER dbi OPTIONS (ADD foo '1', DROP bar);

-- Change the validator
ALTER FOREIGN DATA WRAPPER dbi VALIDATOR bob.myvalidator;
```

---

## DROP FOREIGN DATA WRAPPER

**Purpose**: Remove a foreign-data wrapper

### Synopsis
```sql
DROP FOREIGN DATA WRAPPER [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the FDW does not exist (notice issued) |
| `name` | Name of an existing foreign-data wrapper |
| `CASCADE` | Automatically drop dependent objects (foreign tables, servers) and their dependents |
| `RESTRICT` | Refuse if any objects depend on the FDW (default) |

### Key Constraints
- The current user must be the **owner** of the foreign-data wrapper.
- `IF EXISTS` is a PostgreSQL extension; otherwise conforms to ISO/IEC 9075-9 (SQL/MED).

### Examples
```sql
DROP FOREIGN DATA WRAPPER dbi;
```

---

## CREATE SERVER

**Purpose**: Define a new foreign server

### Synopsis
```sql
CREATE SERVER [ IF NOT EXISTS ] server_name [ TYPE 'server_type' ]
    [ VERSION 'server_version' ]
    FOREIGN DATA WRAPPER fdw_name
    [ OPTIONS ( option 'value' [, ... ] ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `server_name` | Name of the foreign server; must be unique within the database |
| `TYPE 'server_type'` | Optional server type, potentially useful to the FDW |
| `VERSION 'server_version'` | Optional server version, potentially useful to the FDW |
| `FOREIGN DATA WRAPPER fdw_name` | The FDW that manages this server (required) |
| `OPTIONS ( option 'value' [, ...] )` | Server options, typically connection details (e.g., `host`, `dbname`, `port`); names/values are FDW-specific |

### Key Constraints
- The creator becomes the server's owner.
- Requires **USAGE privilege on the foreign-data wrapper** (`fdw_name`).
- Server name must be unique within the database.
- A foreign server typically encapsulates connection information; additional user-specific connection info is supplied via user mappings.
- If the foreign server supports sort pushdown, it must have the same sort ordering as the local server.
- When using `dblink`, the server name can be passed to `dblink_connect`; USAGE privilege on the server is required.
- Conforms to ISO/IEC 9075-9 (SQL/MED).

### Examples
```sql
CREATE SERVER myserver FOREIGN DATA WRAPPER postgres_fdw OPTIONS
    (host 'foo', dbname 'foodb', port '5432');
```

---

## ALTER SERVER

**Purpose**: Change the definition of a foreign server

### Synopsis
```sql
ALTER SERVER name [ VERSION 'new_version' ]
    [ OPTIONS ( [ ADD | SET | DROP ] option ['value'] [, ... ] ) ]

ALTER SERVER name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }

ALTER SERVER name RENAME TO new_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of an existing server |
| `VERSION 'new_version'` | New server version string |
| `OPTIONS ( ADD \| SET \| DROP )` | Change server options; `ADD` assumed if no action specified; names must be unique |
| `new_owner` | New owner of the foreign server |
| `new_name` | New name for the foreign server |

### Key Constraints
- To alter a server you must be its **owner**.
- To alter the owner, you must be able to `SET ROLE` to the new owning role and have **USAGE privilege on the server's foreign-data wrapper** (superusers satisfy all criteria automatically).
- At least one clause is required in the first form.
- Option names/values are validated using the server's FDW library.
- `OWNER TO` and `RENAME` forms are PostgreSQL extensions; otherwise conforms to SQL/MED.

### Examples
```sql
-- Add connection options
ALTER SERVER foo OPTIONS (host 'foo', dbname 'foodb');

-- Change version and a host option
ALTER SERVER foo VERSION '8.4' OPTIONS (SET host 'baz');
```

---

## DROP SERVER

**Purpose**: Remove a foreign server descriptor

### Synopsis
```sql
DROP SERVER [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the server does not exist (notice issued) |
| `name` | Name of an existing server |
| `CASCADE` | Automatically drop dependent objects (e.g., user mappings) and their dependents |
| `RESTRICT` | Refuse if any objects depend on the server (default) |

### Key Constraints
- The current user must be the **owner** of the server.
- `IF EXISTS` is a PostgreSQL extension; otherwise conforms to ISO/IEC 9075-9 (SQL/MED).

### Examples
```sql
DROP SERVER IF EXISTS foo;
```

---

## CREATE FOREIGN TABLE

**Purpose**: Define a new foreign table

### Synopsis
```sql
CREATE FOREIGN TABLE [ IF NOT EXISTS ] table_name ( [
    { column_name data_type [ OPTIONS ( option 'value' [, ... ] ) ]
      [ COLLATE collation ] [ column_constraint [ ... ] ]
    | table_constraint
    | LIKE source_table [ like_option ... ] }
    [, ... ]
])
[ INHERITS ( parent_table [, ... ] ) ]
    SERVER server_name
[ OPTIONS ( option 'value' [, ... ] ) ]

CREATE FOREIGN TABLE [ IF NOT EXISTS ] table_name
    PARTITION OF parent_table [ (
    { column_name [ WITH OPTIONS ] [ column_constraint [ ... ] ]
    | table_constraint }
    [, ... ]
)]
{ FOR VALUES partition_bound_spec | DEFAULT }
    SERVER server_name
[ OPTIONS ( option 'value' [, ... ] ) ]
```

### Column Constraint
```sql
[ CONSTRAINT constraint_name ]
{ NOT NULL [ NO INHERIT ] |
  NULL |
  CHECK ( expression ) [ NO INHERIT ] |
  DEFAULT default_expr |
  GENERATED ALWAYS AS ( generation_expr ) [ STORED | VIRTUAL ] }
[ ENFORCED | NOT ENFORCED ]
```

### Table Constraint
```sql
[ CONSTRAINT constraint_name ]
{ NOT NULL column_name [ NO INHERIT ] |
  CHECK ( expression ) [ NO INHERIT ] }
[ ENFORCED | NOT ENFORCED ]
```

### LIKE Options
```sql
{ INCLUDING | EXCLUDING } { COMMENTS | CONSTRAINTS | DEFAULTS | GENERATED | STATISTICS | ALL }
```

### Partition Bound Spec
```sql
-- List partition
IN ( partition_bound_expr [, ...] )

-- Range partition
FROM ( { partition_bound_expr | MINVALUE | MAXVALUE } [, ...] )
TO ( { partition_bound_expr | MINVALUE | MAXVALUE } [, ...] )

-- Hash partition
WITH ( MODULUS numeric_literal, REMAINDER numeric_literal )
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF NOT EXISTS` | Do not error if a relation with the same name exists (notice issued) |
| `table_name` | Name (optionally schema-qualified) of the foreign table |
| `column_name` / `data_type` | Column name and its data type (may include array specifiers) |
| `COLLATE collation` | Assign a collation to a collatable column |
| `INHERITS ( parent_table [, ...] )` | Inherit all columns from parent tables (plain tables or foreign tables) |
| `PARTITION OF parent_table` | Create the foreign table as a partition of `parent_table` with specified bounds |
| `LIKE source_table` | Copy column names, data types, and NOT NULL constraints from `source_table` |
| `SERVER server_name` | Existing foreign server to use for the table (required) |
| `OPTIONS` | Table- or column-level options; FDW-specific, validated by the FDW validator |

### Supported Column Constraints
| Constraint | Notes |
|------------|-------|
| `NOT NULL` / `NULL` | NULL allowed is the default; `NULL` clause is for non-standard compatibility |
| `CHECK ( expr )` | Cannot contain subqueries; may reference `tableoid` but no other system column |
| `DEFAULT default_expr` | Variable-free expression; used in subsequent INSERT/UPDATE |
| `GENERATED ALWAYS AS ( expr )` | Generated column; `VIRTUAL` (default) computed on read, `STORED` computed on write |

> Only `CHECK` and `NOT NULL` constraints are supported (no `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `EXCLUDE`).

### Key Constraints
- The table is owned by the user issuing the command; created in the current schema unless schema-qualified.
- Requires **USAGE privilege on the foreign server** and **USAGE privilege on all column data types**.
- The foreign table name must be distinct from any other relation (table, sequence, index, view, materialized view, foreign table) in the same schema. It also must not match any existing data type name in the same schema (a composite type is auto-created).
- Constraints (`CHECK`, `NOT NULL`) are **not enforced** by core PostgreSQL or by most FDWs — they are assumed to hold and used for query optimization. They should represent constraints enforced by the remote server. Mismatched constraints can produce errors or incorrect query results.
- **Partitioning**: A foreign table may be created as a partition of a partitioned table via `PARTITION OF`. It is **not allowed** if the parent table has `UNIQUE` indexes (see also `ALTER TABLE ATTACH PARTITION`). When a foreign table is a partition, an implicit partition-constraint applies; the user must ensure the remote side enforces it.
- Row movement: `UPDATE` changing the partition key may move a row from a local partition to a foreign-table partition (if the FDW supports tuple routing), but moving a row **from a foreign-table partition to another partition is not currently possible** (such UPDATE will fail).
- Generated (stored) columns are computed locally on insert/update and handed to the FDW; consistency of returned values is not enforced.
- `INHERITS` parent tables can be plain tables or foreign tables.
- `LIKE` here supports a subset of options (`COMMENTS`, `CONSTRAINTS`, `DEFAULTS`, `GENERATED`, `STATISTICS`, `ALL`); it does not merge like-named columns (error on duplicate names).
- `TRUNCATE` cannot be used on a foreign table (foreign tables hold no local data). On a partitioned table, foreign-table partitions are skipped by `TRUNCATE`.
- `COPY FROM` (writing) cannot target a foreign table; `COPY TO` (reading) is supported.
- Largely conforms to SQL standard; `NULL` constraints, zero-column foreign tables, column defaults, inheritance, and `LIKE` are PostgreSQL extensions.

### Examples
```sql
-- Foreign table accessed through server film_server
CREATE FOREIGN TABLE films (
    code      char(5) NOT NULL,
    title     varchar(40) NOT NULL,
    did       integer NOT NULL,
    date_prod date,
    kind      varchar(10),
    len       interval hour to minute
)
SERVER film_server;

-- Foreign table as a range partition, accessed through server_07
CREATE FOREIGN TABLE measurement_y2016m07
    PARTITION OF measurement FOR VALUES FROM ('2016-07-01') TO ('2016-08-01')
    SERVER server_07;
```

---

## ALTER FOREIGN TABLE

**Purpose**: Change the definition of a foreign table

### Synopsis
```sql
ALTER FOREIGN TABLE [ IF EXISTS ] [ ONLY ] name [ * ]
    action [, ... ]

ALTER FOREIGN TABLE [ IF EXISTS ] [ ONLY ] name [ * ]
    RENAME [ COLUMN ] column_name TO new_column_name

ALTER FOREIGN TABLE [ IF EXISTS ] name
    RENAME TO new_name

ALTER FOREIGN TABLE [ IF EXISTS ] name
    SET SCHEMA new_schema
```

### Actions
```sql
ADD [ COLUMN ] column_name data_type [ COLLATE collation ] [ column_constraint [ ... ] ]
DROP [ COLUMN ] [ IF EXISTS ] column_name [ RESTRICT | CASCADE ]
ALTER [ COLUMN ] column_name [ SET DATA ] TYPE data_type [ COLLATE collation ]
ALTER [ COLUMN ] column_name SET DEFAULT expression
ALTER [ COLUMN ] column_name DROP DEFAULT
ALTER [ COLUMN ] column_name { SET | DROP } NOT NULL
ALTER [ COLUMN ] column_name SET STATISTICS integer
ALTER [ COLUMN ] column_name SET ( attribute_option = value [, ... ] )
ALTER [ COLUMN ] column_name RESET ( attribute_option [, ... ] )
ALTER [ COLUMN ] column_name SET STORAGE { PLAIN | EXTERNAL | EXTENDED | MAIN | DEFAULT }
ALTER [ COLUMN ] column_name OPTIONS ( [ ADD | SET | DROP ] option ['value'] [, ... ])
ADD table_constraint [ NOT VALID ]
VALIDATE CONSTRAINT constraint_name
DROP CONSTRAINT [ IF EXISTS ] constraint_name [ RESTRICT | CASCADE ]
DISABLE TRIGGER [ trigger_name | ALL | USER ]
ENABLE TRIGGER [ trigger_name | ALL | USER ]
ENABLE REPLICA TRIGGER trigger_name
ENABLE ALWAYS TRIGGER trigger_name
SET WITHOUT OIDS
INHERIT parent_table
NO INHERIT parent_table
OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
OPTIONS ( [ ADD | SET | DROP ] option ['value'] [, ... ])
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the table does not exist (notice issued) |
| `ONLY` / `*` | Alter only the named table; `*` explicitly includes descendant tables |
| `name` | Existing foreign table (optionally schema-qualified) |
| `CASCADE` | Drop dependent objects (e.g., views) when dropping a column/constraint |
| `RESTRICT` | Refuse if dependents exist (default) |
| `new_schema` | Schema to move the foreign table into |
| `parent_table` | Parent table to inherit from / stop inheriting from |

### Key Constraints
- You must **own the table**; to change schema you also need **CREATE** on the new schema; to alter the owner you must be able to `SET ROLE` to the new role and that role must have CREATE on the table's schema; to add/alter a column type you need **USAGE** on the data type.
- Adding/dropping columns, adding `NOT NULL`/`CHECK`, or changing a column type has **no effect on underlying remote storage** — it only changes PostgreSQL's view of the table. Consistency with the foreign server is **not checked**; the user must ensure the definition matches the remote side.
- Constraints added with `ADD table_constraint` are only `CHECK` and `NOT NULL`. `NOT VALID` (CHECK only) records the constraint without assuming it holds; `VALIDATE CONSTRAINT` later marks it valid (without verifying).
- `SET STORAGE` only takes effect if the FDW chooses to honor it.
- `DROP COLUMN` may drop the only column, leaving a zero-column foreign table (a PostgreSQL extension).
- Multiple actions (except `RENAME`/`SET SCHEMA`) can be combined in one command.
- `ADD`, `DROP`, `SET DATA TYPE` conform to SQL standard; other forms are PostgreSQL extensions.

### Examples
```sql
-- Mark a column NOT NULL
ALTER FOREIGN TABLE distributors ALTER COLUMN street SET NOT NULL;

-- Change table options
ALTER FOREIGN TABLE myschema.distributors
    OPTIONS (ADD opt1 'value', SET opt2 'value2', DROP opt3);
```

---

## DROP FOREIGN TABLE

**Purpose**: Remove a foreign table

### Synopsis
```sql
DROP FOREIGN TABLE [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the table does not exist (notice issued) |
| `name` | Name (optionally schema-qualified) of the foreign table to drop |
| `CASCADE` | Automatically drop dependent objects (e.g., views) and their dependents |
| `RESTRICT` | Refuse if any objects depend on the table (default) |

### Key Constraints
- Only the **owner** of a foreign table can remove it.
- Conforms to ISO/IEC 9075-9 (SQL/MED), except that the standard allows only one foreign table per command. `IF EXISTS` is a PostgreSQL extension.

### Examples
```sql
DROP FOREIGN TABLE films, distributors;
```

---

## CREATE USER MAPPING

**Purpose**: Define a new mapping of a user to a foreign server

### Synopsis
```sql
CREATE USER MAPPING [ IF NOT EXISTS ] FOR { user_name | USER | CURRENT_ROLE | CURRENT_USER | PUBLIC }
    SERVER server_name
    [ OPTIONS ( option 'value' [ , ... ] ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF NOT EXISTS` | Do not error if a mapping for the given user/server already exists (notice issued) |
| `user_name` | Existing user mapped to the foreign server; `CURRENT_ROLE`/`CURRENT_USER`/`USER` match the current user |
| `PUBLIC` | Create a public mapping used when no user-specific mapping applies |
| `server_name` | Existing foreign server for which the mapping is created |
| `OPTIONS ( option 'value' [, ...] )` | Mapping options, typically the remote `user` and `password`; FDW-specific, names must be unique |

### Key Constraints
- The owner of a foreign server can create user mappings for that server **for any user**.
- A user can create a mapping for their own user name if granted **USAGE privilege on the server**.
- Option names must be unique; allowed names/values are specific to the server's FDW.
- Conforms to ISO/IEC 9075-9 (SQL/MED).

### Examples
```sql
CREATE USER MAPPING FOR bob SERVER foo OPTIONS (user 'bob', password 'secret');
```

---

## ALTER USER MAPPING

**Purpose**: Change the definition of a user mapping

### Synopsis
```sql
ALTER USER MAPPING FOR { user_name | USER | CURRENT_ROLE | CURRENT_USER | SESSION_USER | PUBLIC }
    SERVER server_name
    OPTIONS ( [ ADD | SET | DROP ] option ['value'] [, ... ] )
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `user_name` | User name of the mapping; `CURRENT_ROLE`/`CURRENT_USER`/`USER` match current user; `PUBLIC` matches all present and future users |
| `server_name` | Server name of the user mapping |
| `OPTIONS ( ADD \| SET \| DROP )` | Change mapping options; new options override previous; `ADD` assumed if no action specified; names must be unique |

### Key Constraints
- The owner of a foreign server can alter user mappings for that server **for any user**.
- A user can alter a mapping for their own user name if granted **USAGE privilege on the server**.
- Options are validated by the server's FDW.
- Conforms to ISO/IEC 9075-9 (SQL/MED). PostgreSQL diverges from the standard by requiring the `FOR` keyword (for consistency with CREATE/DROP USER MAPPING).

### Examples
```sql
ALTER USER MAPPING FOR bob SERVER foo OPTIONS (SET password 'public');
```

---

## DROP USER MAPPING

**Purpose**: Remove a user mapping for a foreign server

### Synopsis
```sql
DROP USER MAPPING [ IF EXISTS ] FOR { user_name | USER | CURRENT_ROLE | CURRENT_USER | PUBLIC } SERVER server_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the user mapping does not exist (notice issued) |
| `user_name` | User name of the mapping; `CURRENT_ROLE`/`CURRENT_USER`/`USER` match current user; `PUBLIC` matches all users |
| `server_name` | Server name of the user mapping |

### Key Constraints
- The owner of a foreign server can drop user mappings for that server **for any user**.
- A user can drop a mapping for their own user name if granted **USAGE privilege on the server**.
- `IF EXISTS` is a PostgreSQL extension; otherwise conforms to ISO/IEC 9075-9 (SQL/MED).

### Examples
```sql
DROP USER MAPPING IF EXISTS FOR bob SERVER foo;
```

---

## IMPORT FOREIGN SCHEMA

**Purpose**: Import table definitions from a foreign server

### Synopsis
```sql
IMPORT FOREIGN SCHEMA remote_schema
    [ { LIMIT TO | EXCEPT } ( table_name [, ...] ) ]
    FROM SERVER server_name
    INTO local_schema
    [ OPTIONS ( option 'value' [, ... ] ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `remote_schema` | The remote schema to import from; specific meaning depends on the FDW |
| `LIMIT TO ( table_name [, ...] )` | Import only foreign tables matching one of the given names; others ignored |
| `EXCEPT ( table_name [, ...] )` | Exclude the listed tables; all other tables in the remote schema are imported |
| `server_name` | The foreign server to import from |
| `local_schema` | The (already existing) local schema in which foreign tables are created |
| `OPTIONS ( option 'value' [, ...] )` | Import-time options; FDW-specific |

### Key Constraints
- New foreign tables are owned by the user issuing the command and created with column definitions/options matching the remote tables.
- By default, **all tables and views** in the remote schema are imported; `LIMIT TO` restricts to a subset, `EXCEPT` excludes specific tables.
- The target (`local_schema`) must already exist.
- Requires **USAGE privilege on the foreign server** and **CREATE privilege on the target schema**.
- Conforms to the SQL standard; the `OPTIONS` clause is a PostgreSQL extension.

### Examples
```sql
-- Import all tables from remote schema foreign_films into local schema films
IMPORT FOREIGN SCHEMA foreign_films
    FROM SERVER film_server INTO films;

-- Import only actors and directors
IMPORT FOREIGN SCHEMA foreign_films LIMIT TO (actors, directors)
    FROM SERVER film_server INTO films;
```

---

## Key Constraints and Limits

### Privilege Summary
| Operation | Required Privilege |
|-----------|-------------------|
| CREATE/ALTER/DROP FOREIGN DATA WRAPPER | Superuser only (create/alter/own) |
| CREATE SERVER | USAGE on the FDW |
| ALTER SERVER | Owner of the server; for OWNER TO also USAGE on the FDW |
| DROP SERVER | Owner of the server |
| CREATE FOREIGN TABLE | USAGE on the foreign server; USAGE on column data types |
| ALTER FOREIGN TABLE | Owner; CREATE on new schema (SET SCHEMA); USAGE on data types (add/alter column) |
| DROP FOREIGN TABLE | Owner of the table |
| CREATE/ALTER/DROP USER MAPPING | Server owner (for any user) or self with USAGE on the server |
| IMPORT FOREIGN SCHEMA | USAGE on the foreign server; CREATE on the target schema |

### Foreign Table Limitations
| Limit | Description |
|-------|-------------|
| Supported constraints | Only `CHECK` and `NOT NULL` (not enforced locally; assumed true for optimization) |
| `UNIQUE`/`PRIMARY KEY`/`FOREIGN KEY`/`EXCLUDE` | Not supported on foreign tables |
| `TRUNCATE` | Not applicable to foreign tables (no local data); foreign-table partitions are skipped |
| `COPY FROM` | Cannot write into a foreign table |
| `COPY TO` | Reading from a foreign table is supported |
| As partition | Allowed via `PARTITION OF` unless parent has UNIQUE indexes |
| Row movement out | Cannot move a row from a foreign-table partition to another partition |
| Constraint enforcement | Remote server's responsibility; mismatches may yield incorrect results |

### Identifier Uniqueness
| Object | Scope |
|--------|-------|
| Foreign-data wrapper name | Unique within the database |
| Foreign server name | Unique within the database |
| Foreign table name | Distinct from any relation (and data type) in the same schema |
| FDW/server/table/user-mapping options | Option names must be unique (table vs column options may share a name) |

---

## See Also

- table-definition.md (for CREATE TABLE, partitioning)
- object-definition.md (for schema/object management)
- security-access.md (for privilege semantics)
- `../testing/domains/logical-replication.md` (FDW/foreign table interaction with replication)
