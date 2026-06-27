# Database Administration Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-<cmd>.html

---

## CREATE DATABASE

**Purpose**: Create a new database

### Synopsis
```sql
CREATE DATABASE name
    [ [ WITH ] [ OWNER [=] user_name ]
    [ TEMPLATE [=] template ]
    [ ENCODING [=] encoding ]
    [ STRATEGY [=] strategy ]
    [ LOCALE [=] locale ]
    [ LC_COLLATE [=] lc_collate ]
    [ LC_CTYPE [=] lc_ctype ]
    [ BUILTIN_LOCALE [=] builtin_locale ]
    [ ICU_LOCALE [=] icu_locale ]
    [ ICU_RULES [=] icu_rules ]
    [ LOCALE_PROVIDER [=] locale_provider ]
    [ COLLATION_VERSION = collation_version ]
    [ TABLESPACE [=] tablespace_name ]
    [ ALLOW_CONNECTIONS [=] allowconn ]
    [ CONNECTION LIMIT [=] connlimit ]
    [ IS_TEMPLATE [=] istemplate ]
    [ OID [=] oid ] ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the database to create (max 63 bytes, alphabetic first character) |
| `OWNER` | Role that will own the new database; `DEFAULT` = executing user |
| `TEMPLATE` | Template database to clone (`DEFAULT` = `template1`; `template0` for pristine) |
| `ENCODING` | Character set encoding (e.g. `'SQL_ASCII'`, `'UTF8'`) |
| `STRATEGY` | Creation strategy: `WAL_LOG` (default, block-by-block) or `FILE_COPY` |
| `LOCALE` | Sets default collation order and character classification |
| `LC_COLLATE` | OS-level `LC_COLLATE` (overrides `LOCALE` for libc provider) |
| `LC_CTYPE` | OS-level `LC_CTYPE` (overrides `LOCALE` for libc provider) |
| `BUILTIN_LOCALE` | Builtin provider locale (`C`, `C.UTF-8`, `PG_UNICODE_FAST`) |
| `ICU_LOCALE` | ICU locale for default collation (requires ICU provider) |
| `ICU_RULES` | Additional ICU collation rules |
| `LOCALE_PROVIDER` | Collation provider: `builtin`, `icu`, or `libc` |
| `COLLATION_VERSION` | Collation version string (normally omitted; used by pg_upgrade) |
| `TABLESPACE` | Default tablespace for objects created in this database |
| `ALLOW_CONNECTIONS` | If false, no one can connect (default true) |
| `CONNECTION LIMIT` | Max concurrent connections (-1 = no limit, default) |
| `IS_TEMPLATE` | If true, any user with `CREATEDB` may clone it (default false) |
| `OID` | Object identifier (primarily for pg_upgrade; <16384 restricted) |

### Key Constraints
- **Cannot be executed inside a transaction block.**
- Requires superuser or `CREATEDB` privilege.
- By default the new database is cloned from `template1`; `TEMPLATE template0` yields a pristine database.
- No other session may be connected to the template database while it is being copied; `CREATE DATABASE` fails if another connection exists, and new connections to the template are locked out until completion.
- The encoding and locale settings must match those of the template database, **except** when `template0` is used as the template.
- The character set encoding must be compatible with the chosen `LC_COLLATE`/`LC_CTYPE`. If the locale is `C`/`POSIX`, all encodings are allowed; for other locales only one encoding works (on Windows, UTF-8 works with any locale).
- Superusers can specify `SQL_ASCII` regardless of locale (deprecated; may misbehave).
- Database-level config parameters (`ALTER DATABASE ... SET`) and database-level permissions (`GRANT`) are **not** copied from the template.
- `CONNECTION LIMIT` is enforced approximately and not against superusers or background workers.
- Database names must have an alphabetic first character and are limited to **63 bytes**.
- Optional parameters can be written in any order.

### Examples
```sql
-- Create a new database
CREATE DATABASE lusiadas;

-- Create a database owned by another user with a default tablespace
CREATE DATABASE sales OWNER salesapp TABLESPACE salesspace;

-- Create a database with a different locale (template0 required)
CREATE DATABASE music LOCALE 'sv_SE.utf8' TEMPLATE template0;

-- Create a database with a different locale AND encoding
CREATE DATABASE music2 LOCALE 'sv_SE.iso885915' ENCODING LATIN9 TEMPLATE template0;
```

---

## ALTER DATABASE

**Purpose**: Change the attributes of a database

### Synopsis
```sql
ALTER DATABASE name [ [ WITH ] option [ ... ] ]
where option can be:
    ALLOW_CONNECTIONS allowconn
    CONNECTION LIMIT connlimit
    IS_TEMPLATE istemplate

ALTER DATABASE name RENAME TO new_name
ALTER DATABASE name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER DATABASE name SET TABLESPACE new_tablespace
ALTER DATABASE name REFRESH COLLATION VERSION
ALTER DATABASE name SET configuration_parameter { TO | = } { value | DEFAULT }
ALTER DATABASE name SET configuration_parameter FROM CURRENT
ALTER DATABASE name RESET configuration_parameter
ALTER DATABASE name RESET ALL
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the database to alter |
| `ALLOW_CONNECTIONS` | If false, no one can connect |
| `CONNECTION LIMIT` | Max concurrent connections (-1 = no limit) |
| `IS_TEMPLATE` | If true, clonable by any user with `CREATEDB` |
| `new_name` | New database name (current database cannot be renamed) |
| `new_owner` | New owner (must be able to `SET ROLE` to it, plus `CREATEDB`) |
| `new_tablespace` | New default tablespace (cannot run inside a transaction block) |
| `REFRESH COLLATION VERSION` | Update stored collation version |
| `configuration_parameter` | Session-default run-time variable for the database |

### Key Constraints
- Only the database owner or a superuser can change per-database settings.
- Renaming: only owner or superuser; non-superuser owners also need `CREATEDB`; the **current database cannot be renamed**.
- Changing owner: must be able to `SET ROLE` to the new owner and have `CREATEDB` privilege.
- `SET TABLESPACE` physically moves tables/indexes in the old default tablespace to the new one; the new default tablespace must be empty for this database, and no one can be connected. **Cannot be executed inside a transaction block.**
- Session-default settings override `postgresql.conf`/command-line defaults; role-specific settings override database-specific ones on conflict.
- Certain configuration variables cannot be set this way, or only by a superuser.

### Examples
```sql
-- Disable index scans by default in database test
ALTER DATABASE test SET enable_indexscan TO off;

-- Reset a database-specific setting
ALTER DATABASE test RESET enable_indexscan;
```

---

## DROP DATABASE

**Purpose**: Remove a database

### Synopsis
```sql
DROP DATABASE [ IF EXISTS ] name [ [ WITH ] ( option [, ...] ) ]
where option can be:
    FORCE
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Don't error if the database does not exist (notice issued) |
| `name` | Name of the database to remove |
| `FORCE` | Terminate all existing connections to the target database |

### Key Constraints
- Only the database owner can execute it.
- **Cannot be executed while connected to the target database** (connect to `postgres` or another database first).
- **Cannot be executed inside a transaction block.**
- Fails if anyone else is connected to the target database, unless `FORCE` is used.
- `FORCE` terminates background worker connections and connections the current user may terminate via `pg_terminate_backend`; it fails if prepared transactions, active logical replication slots, or subscriptions are present.
- **Cannot be undone.**

### Examples
```sql
-- Remove a database (must connect to a different database first)
DROP DATABASE mydb;

-- Force-remove even if connections exist
DROP DATABASE mydb WITH (FORCE);
```

---

## CREATE SCHEMA

**Purpose**: Define a new schema

### Synopsis
```sql
CREATE SCHEMA schema_name [ AUTHORIZATION role_specification ] [ schema_element [ ... ] ]
CREATE SCHEMA AUTHORIZATION role_specification [ schema_element [ ... ] ]
CREATE SCHEMA IF NOT EXISTS schema_name [ AUTHORIZATION role_specification ]
CREATE SCHEMA IF NOT EXISTS AUTHORIZATION role_specification

where role_specification can be:
    user_name | CURRENT_ROLE | CURRENT_USER | SESSION_USER
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `schema_name` | Name of the schema to create (cannot begin with `pg_`) |
| `AUTHORIZATION role_specification` | Role that will own the schema; if schema name omitted, role name is used |
| `schema_element` | Subcommand creating an object within the schema |
| `IF NOT EXISTS` | Do nothing (except notice) if a schema with the same name exists |

### Key Constraints
- The schema name must be distinct from any existing schema in the current database.
- A schema is a namespace; unqualified object names resolve via the `search_path` (the current schema is `current_schema()`, the first entry in `search_path`).
- The invoking user must have the `CREATE` privilege for the current database (superusers bypass this).
- If `AUTHORIZATION` is used, all created objects are owned by that user; to create a schema owned by another role you must be able to `SET ROLE` to that role.
- Accepted subcommands within `CREATE SCHEMA`: `CREATE TABLE`, `CREATE VIEW`, `CREATE INDEX`, `CREATE SEQUENCE`, `CREATE TRIGGER`, and `GRANT`. Subcommands do **not** end with semicolons.
- `IF NOT EXISTS` cannot be combined with `schema_element` subcommands.
- The schema name cannot begin with `pg_` (reserved for system schemas).
- The `public` schema is created by default in every database and is writable by all users by default (grant `CREATE` on `public` is given to `PUBLIC`).
- Schema names are limited to **63 bytes**.
- PostgreSQL allows schemas to contain objects owned by users other than the schema owner (unlike the SQL standard, where the schema owner owns all contained objects).

### Examples
```sql
-- Create a schema
CREATE SCHEMA myschema;

-- Create a schema for user joe (schema will also be named joe)
CREATE SCHEMA AUTHORIZATION joe;

-- Create a schema named test owned by joe, unless it already exists
CREATE SCHEMA IF NOT EXISTS test AUTHORIZATION joe;

-- Create a schema with a table and view inside it
CREATE SCHEMA hollywood
    CREATE TABLE films (title text, release date, awards text[])
    CREATE VIEW winners AS
        SELECT title, release FROM films WHERE awards IS NOT NULL;
```

---

## ALTER SCHEMA

**Purpose**: Change the definition of a schema

### Synopsis
```sql
ALTER SCHEMA name RENAME TO new_name
ALTER SCHEMA name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of an existing schema |
| `new_name` | New schema name (cannot begin with `pg_`) |
| `new_owner` | New owner of the schema |

### Key Constraints
- You must own the schema to use `ALTER SCHEMA`.
- To rename a schema you must also have the `CREATE` privilege for the database.
- To alter the owner, you must be able to `SET ROLE` to the new owning role, and that role must have the `CREATE` privilege for the database.
- The new name cannot begin with `pg_` (reserved for system schemas).

### Examples
```sql
-- Rename a schema
ALTER SCHEMA myschema RENAME TO myschema_new;

-- Change schema owner
ALTER SCHEMA myschema OWNER TO jane;
```

---

## DROP SCHEMA

**Purpose**: Remove a schema

### Synopsis
```sql
DROP SCHEMA [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Don't error if the schema does not exist (notice issued) |
| `name` | Name of a schema to drop |
| `CASCADE` | Automatically drop contained objects and their dependents |
| `RESTRICT` | Refuse if the schema contains any objects (default) |

### Key Constraints
- A schema can only be dropped by its owner or a superuser.
- The owner can drop the schema (and all contained objects) even if they do not own some objects within it.
- `CASCADE` may remove objects in **other schemas** besides the one(s) named, due to dependency chains.
- The SQL standard allows only one schema per command; PostgreSQL allows multiple.

### Examples
```sql
-- Remove a schema and everything it contains
DROP SCHEMA mystuff CASCADE;
```

---

## CREATE TABLESPACE

**Purpose**: Define a new tablespace

### Synopsis
```sql
CREATE TABLESPACE tablespace_name
    [ OWNER { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER } ]
    LOCATION 'directory'
    [ WITH ( tablespace_option = value [, ... ] ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `tablespace_name` | Name of the tablespace (cannot begin with `pg_`) |
| `OWNER` | Owning role; defaults to executing user |
| `LOCATION 'directory'` | Absolute path of an existing, empty directory owned by the PostgreSQL system user |
| `tablespace_option` | `seq_page_cost`, `random_page_cost`, `effective_io_concurrency`, `maintenance_io_concurrency` |

### Key Constraints
- Registers a new **cluster-wide** tablespace; the name must be distinct from any existing tablespace in the cluster.
- Only superusers can create tablespaces, but they may assign ownership to non-superusers.
- The directory must already exist (`CREATE TABLESPACE` will not create it), should be empty, and must be owned by the PostgreSQL system user; it must be specified as an absolute path.
- A tablespace cannot be used independently of the cluster in which it is defined.
- **Cannot be executed inside a transaction block.**
- The `tablespace_option` values override the planner's global cost estimates (`seq_page_cost`, etc.) for pages read from tables in that tablespace.
- Tablespaces store database objects' data files; `CREATE DATABASE`/`CREATE TABLE`/`CREATE INDEX`/`ADD CONSTRAINT` may reference the tablespace name.

### Examples
```sql
-- Prepare the directory at the OS level first:
--   mkdir /data/dbs
--   chown postgres:postgres /data/dbs

CREATE TABLESPACE dbspace LOCATION '/data/dbs';

-- Create a tablespace owned by a different user
CREATE TABLESPACE indexspace OWNER genevieve LOCATION '/data/indexes';
```

---

## ALTER TABLESPACE

**Purpose**: Change the definition of a tablespace

### Synopsis
```sql
ALTER TABLESPACE name RENAME TO new_name
ALTER TABLESPACE name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER TABLESPACE name SET ( tablespace_option = value [, ... ] )
ALTER TABLESPACE name RESET ( tablespace_option [, ... ] )
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of an existing tablespace |
| `new_name` | New tablespace name (cannot begin with `pg_`) |
| `new_owner` | New owner of the tablespace |
| `tablespace_option` | `seq_page_cost`, `random_page_cost`, `effective_io_concurrency`, `maintenance_io_concurrency` |

### Key Constraints
- You must own the tablespace to alter its definition.
- To alter the owner, you must also be able to `SET ROLE` to the new owning role.
- The new name cannot begin with `pg_` (reserved for system tablespaces).
- `SET`/`RESET` of `tablespace_option` overrides the planner's global cost estimates for pages read from that tablespace.

### Examples
```sql
-- Rename a tablespace
ALTER TABLESPACE index_space RENAME TO fast_raid;

-- Change tablespace owner
ALTER TABLESPACE index_space OWNER TO mary;

-- Override I/O cost estimates
ALTER TABLESPACE fast_raid SET (random_page_cost = 1.1);
```

---

## DROP TABLESPACE

**Purpose**: Remove a tablespace

### Synopsis
```sql
DROP TABLESPACE [ IF EXISTS ] name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Don't error if the tablespace does not exist (notice issued) |
| `name` | Name of the tablespace to remove |

### Key Constraints
- A tablespace can only be dropped by its owner or a superuser.
- The tablespace must be **empty of all database objects** before it can be dropped.
- Objects in **other databases** might still reside in the tablespace even if no objects in the current database use it.
- If the tablespace is listed in the `temp_tablespaces` setting of any active session, the drop may fail due to temporary files.
- **Cannot be executed inside a transaction block.**

### Examples
```sql
DROP TABLESPACE mystuff;
```

---

## CREATE STATISTICS

**Purpose**: Define extended statistics

### Synopsis
```sql
-- Form 1: univariate statistics on a single expression
CREATE STATISTICS [ [ IF NOT EXISTS ] statistics_name ]
    ON ( expression ) FROM table_name

-- Form 2: multivariate statistics on multiple columns/expressions
CREATE STATISTICS [ [ IF NOT EXISTS ] statistics_name ]
    [ ( statistics_kind [, ... ] ) ]
    ON { column_name | ( expression ) }, { column_name | ( expression ) } [, ...]
    FROM table_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `statistics_name` | Name (optionally schema-qualified) of the statistics object; auto-named if omitted |
| `IF NOT EXISTS` | Don't error if a same-named statistics object exists (name required) |
| `statistics_kind` | Multivariate kind: `ndistinct`, `dependencies`, or `mcv`; all included if omitted |
| `column_name` | Table column covered by the statistics (multivariate only; >= 2 required) |
| `expression` | Expression covered by the statistics |
| `table_name` | Table (or foreign table / materialized view) the statistics are computed on |

### Key Constraints
- Creates an extended statistics object tracking data about a table, foreign table, or materialized view.
- **Form 1** collects univariate statistics for a single expression (benefits similar to an expression index, without index-maintenance overhead); the kind cannot be specified because the kinds apply only to multivariate statistics.
- **Form 2** collects multivariate statistics on multiple columns and/or expressions, optionally specifying which kinds to include; it also automatically collects univariate statistics on any expressions in the list.
- Supported `statistics_kind` values:
  - `ndistinct` — n-distinct statistics
  - `dependencies` — functional dependency statistics
  - `mcv` — most-common values lists
- At least two column names or expressions must be specified for multivariate statistics, and their order is not significant.
- You must be the owner of the table to create a statistics object reading it; once created, the statistics object's ownership is independent of the underlying table(s).
- Statistics are populated by `ANALYZE` (manual or autovacuum); `CREATE STATISTICS` itself does not gather data.
- Extended statistics are **not currently used by the planner for selectivity estimations made for table joins**.
- The statistics name must be distinct from any other statistics object in the same schema; schema names are limited to **63 bytes**.
- See `planner-stats.md` (testing) for how these statistics feed planner estimates: without `dependencies`, the planner assumes `WHERE` conditions on different columns are independent and multiplies selectivities; `mcv` gives detailed per-value distribution and an upper bound on selectivities of absent combinations; `ndistinct` improves `GROUP BY` row-count estimates for correlated expressions.

### Examples
```sql
-- Functional dependency statistics on two correlated columns
CREATE TABLE t1 (a int, b int);
INSERT INTO t1 SELECT i/100, i/500 FROM generate_series(1,1000000) s(i);
ANALYZE t1;

-- Without stats, row count for (a=1 AND b=0) is drastically underestimated.
CREATE STATISTICS s1 (dependencies) ON a, b FROM t1;
ANALYZE t1;
-- Now the row count estimate is more accurate.

-- MCV list on two perfectly correlated columns
CREATE TABLE t2 (a int, b int);
INSERT INTO t2 SELECT mod(i,100), mod(i,100) FROM generate_series(1,1000000) s(i);
CREATE STATISTICS s2 (mcv) ON a, b FROM t2;
ANALYZE t2;

-- ndistinct + automatic per-expression statistics on two expressions
CREATE TABLE t3 (a timestamp);
INSERT INTO t3 SELECT i FROM generate_series('2020-01-01'::timestamp,
    '2020-12-31'::timestamp, '1 minute'::interval) s(i);
ANALYZE t3;
CREATE STATISTICS s3 (ndistinct)
    ON date_trunc('month', a), date_trunc('day', a) FROM t3;
ANALYZE t3;
```

---

## ALTER STATISTICS

**Purpose**: Change the definition of an extended statistics object

### Synopsis
```sql
ALTER STATISTICS name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER STATISTICS name RENAME TO new_name
ALTER STATISTICS name SET SCHEMA new_schema
ALTER STATISTICS name SET STATISTICS { new_target | DEFAULT }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name (optionally schema-qualified) of the statistics object |
| `new_owner` | New owner of the statistics object |
| `new_name` | New name for the statistics object |
| `new_schema` | New schema for the statistics object |
| `new_target` | Statistic-gathering target for subsequent `ANALYZE` operations (0–10000); `DEFAULT` reverts to `default_statistics_target` |

### Key Constraints
- You must own the statistics object to use `ALTER STATISTICS`.
- To change the schema, you must also have `CREATE` privilege on the new schema.
- To alter the owner, you must be able to `SET ROLE` to the new owning role, and that role must have `CREATE` privilege on the statistics object's schema.
- `SET STATISTICS` sets the target in the range **0 to 10000**; `DEFAULT` (or the obsolete `-1`) reverts to the system default `default_statistics_target`.
- The target controls how detailed the statistics gathered by `ANALYZE` are; higher targets produce more accurate estimates at the cost of larger `pg_statistic` storage and longer `ANALYZE` time.

### Examples
```sql
-- Raise the statistics target for a specific statistics object
ALTER STATISTICS s1 SET STATISTICS 500;

-- Revert to the system default
ALTER STATISTICS s1 SET STATISTICS DEFAULT;

-- Rename and move schema
ALTER STATISTICS s1 RENAME TO orders_stats;
ALTER STATISTICS s1 SET SCHEMA reporting;
```

---

## DROP STATISTICS

**Purpose**: Remove extended statistics

### Synopsis
```sql
DROP STATISTICS [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Don't error if the statistics object does not exist (notice issued) |
| `name` | Name (optionally schema-qualified) of the statistics object to drop |
| `CASCADE` | No effect (no dependencies on statistics) |
| `RESTRICT` | No effect (default) |

### Key Constraints
- Only the statistics object's owner, the schema owner, or a superuser can drop a statistics object.
- `CASCADE`/`RESTRICT` have no effect because there are no dependencies on statistics objects.

### Examples
```sql
-- Destroy two statistics objects in different schemas
DROP STATISTICS IF EXISTS accounting.users_uid_creation, public.grants_user_role;
```

---

## COMMENT

**Purpose**: Define or change the comment of an object

### Synopsis
```sql
COMMENT ON {
    ACCESS METHOD object_name |
    AGGREGATE aggregate_name ( aggregate_signature ) |
    CAST (source_type AS target_type) |
    COLLATION object_name |
    COLUMN relation_name.column_name |
    CONSTRAINT constraint_name ON table_name |
    CONSTRAINT constraint_name ON DOMAIN domain_name |
    CONVERSION object_name |
    DATABASE object_name |
    DOMAIN object_name |
    EXTENSION object_name |
    EVENT TRIGGER object_name |
    FOREIGN DATA WRAPPER object_name |
    FOREIGN TABLE object_name |
    FUNCTION function_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ] |
    INDEX object_name |
    LARGE OBJECT large_object_oid |
    MATERIALIZED VIEW object_name |
    OPERATOR operator_name (left_type, right_type) |
    OPERATOR CLASS object_name USING index_method |
    OPERATOR FAMILY object_name USING index_method |
    POLICY policy_name ON table_name |
    [ PROCEDURAL ] LANGUAGE object_name |
    PROCEDURE procedure_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ] |
    PUBLICATION object_name |
    ROLE object_name |
    ROUTINE routine_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ] |
    RULE rule_name ON table_name |
    SCHEMA object_name |
    SEQUENCE object_name |
    SERVER object_name |
    STATISTICS object_name |
    SUBSCRIPTION object_name |
    TABLE object_name |
    TABLESPACE object_name |
    TEXT SEARCH CONFIGURATION object_name |
    TEXT SEARCH DICTIONARY object_name |
    TEXT SEARCH PARSER object_name |
    TEXT SEARCH TEMPLATE object_name |
    TRANSFORM FOR type_name LANGUAGE lang_name |
    TRIGGER trigger_name ON table_name |
    TYPE object_name |
    VIEW object_name
} IS { string_literal | NULL }

where aggregate_signature is:
    * | [ argmode ] [ argname ] argtype [ , ... ] |
      [ [ argmode ] [ argname ] argtype [ , ... ] ] ORDER BY [ argmode ] [ argname ] argtype [ , ... ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `object_name` | Name of the object to comment (schema-qualifiable for schema-residing objects) |
| `relation_name.column_name` | Column to comment; relation must be a table, view, composite type, or foreign table |
| `table_name` / `domain_name` | Parent table/domain for a constraint, trigger, rule, or policy |
| `source_type` / `target_type` | Source/target data type of a cast |
| `argmode` | Argument mode: `IN`, `OUT`, `INOUT`, `VARIADIC` (default `IN`; `OUT` ignored) |
| `argname` | Argument name (ignored; only types determine identity) |
| `argtype` | Argument data type of a function/procedure/aggregate |
| `large_object_oid` | OID of the large object |
| `left_type` / `right_type` | Operator argument data types; `NONE` for a prefix operator's missing arg |
| `PROCEDURAL` | Noise word |
| `type_name` / `lang_name` | Data type / language of a transform |
| `string_literal` | New comment contents |
| `NULL` | Drop the comment |

### Key Constraints
- Stores a comment about a database object; comments are stored in the `pg_description` system catalog (shared objects such as databases, roles, and tablespaces use `pg_shdescription`).
- Only **one** comment string is stored per object; re-issue `COMMENT` to modify, and use `IS NULL` to remove.
- Comments are **automatically dropped when their object is dropped**.
- A `SHARE UPDATE EXCLUSIVE` lock is acquired on the object being commented.
- For most object kinds, only the owner can set the comment. For roles, you must be superuser (to comment a superuser role) or have `CREATEROLE` plus `ADMIN OPTION` on the target role. For access methods, you must be superuser.
- There is **no security mechanism for viewing comments**: any connected user can see all comments for objects in the database, and any user can see comments for shared objects cluster-wide. Do not put security-critical information in comments.
- Comments are retrieved via psql's `\d` commands or the built-in functions `obj_description`, `col_description`, and `shobj_description`.
- Object names are limited to **63 bytes**.

### Examples
```sql
-- Attach and remove a comment on a table
COMMENT ON TABLE mytable IS 'This is my table.';
COMMENT ON TABLE mytable IS NULL;

COMMENT ON COLUMN my_table.my_column IS 'Employee ID number';
COMMENT ON DATABASE my_database IS 'Development Database';
COMMENT ON FUNCTION my_function (timestamp) IS 'Returns Roman Numeral';
COMMENT ON INDEX my_index IS 'Enforces uniqueness on employee ID';
COMMENT ON SCHEMA my_schema IS 'Departmental data';
COMMENT ON STATISTICS my_statistics IS 'Improves planner row estimations';
COMMENT ON TABLESPACE my_tablespace IS 'Tablespace for indexes';
COMMENT ON TYPE complex IS 'Complex number data type';
COMMENT ON VIEW my_view IS 'View of departmental costs';
COMMENT ON CONSTRAINT bar_col_cons ON bar IS 'Constrains column col';
COMMENT ON POLICY my_policy ON mytable IS 'Filter rows by users';
COMMENT ON ROLE my_role IS 'Administration group for finance tables';
COMMENT ON LARGE OBJECT 346344 IS 'Planning document';
COMMENT ON OPERATOR - (NONE, integer) IS 'Unary minus';
```

---

## Key Constraints and Limits

### Identifier Limits
| Constraint | Limit |
|------------|-------|
| Database name | 63 bytes, alphabetic first character |
| Schema name | 63 bytes, cannot begin with `pg_` |
| Tablespace name | 63 bytes, cannot begin with `pg_` |
| Statistics object name | 63 bytes |
| Role/user name | 63 bytes |

### Transaction-Block Restrictions
The following commands **cannot be executed inside a transaction block**:
- `CREATE DATABASE`
- `ALTER DATABASE ... SET TABLESPACE`
- `DROP DATABASE`
- `CREATE TABLESPACE`
- `DROP TABLESPACE`

### Privilege Summary
| Action | Required Privilege |
|--------|--------------------|
| `CREATE DATABASE` | Superuser or `CREATEDB` |
| `CREATE SCHEMA` | `CREATE` on the current database (superuser bypasses) |
| `CREATE TABLESPACE` | Superuser (ownership may be assigned to non-superusers) |
| `CREATE STATISTICS` | Owner of the underlying table |
| `COMMENT` | Owner of the object (superuser for roles/access methods; `CREATEROLE`+`ADMIN OPTION` for non-superuser roles) |

### Reserved Name Prefix
Names beginning with `pg_` are reserved for system objects and cannot be used for schemas, tablespaces, or (renamed) system schemas/tablespaces.

---

## See Also

- table-definition.md (for CREATE/ALTER/DROP TABLE)
- maintenance.md (for ANALYZE, CLUSTER, VACUUM)
- security-access.md (for GRANT/REVOKE, ALTER DEFAULT PRIVILEGES)
- replication.md (for CREATE/ALTER SUBSCRIPTION, PUBLICATION)
