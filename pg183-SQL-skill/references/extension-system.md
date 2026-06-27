# Extension & System Object Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-<cmd>.html

---

## CREATE EXTENSION

**Purpose**: Install a new extension into the current database

### Synopsis
```sql
CREATE EXTENSION [ IF NOT EXISTS ] extension_name
       [ WITH ] [ SCHEMA schema_name ]
                [ VERSION version ]
                [ CASCADE ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF NOT EXISTS` | Do not error if an extension with the same name already exists; issue a notice instead. No guarantee the existing extension matches the currently-available script. |
| `extension_name` | Name of the extension to install. PostgreSQL reads `extension_name.control` from the server's extension control path (`extension_control_path`). |
| `SCHEMA schema_name` | Schema in which to install the extension's objects (only if the extension is relocatable). Schema must already exist. If omitted, the extension's control-file schema or the current default object-creation schema is used. |
| `VERSION version` | Version to install (identifier or string literal). Defaults to the version named in the extension's control file. |
| `CASCADE` | Automatically install any extensions this extension depends on (and their dependencies, recursively). The `SCHEMA` clause applies to all auto-installed extensions; other options are not applied to them. |

### Key Constraints
- There must not be an extension of the same name already loaded (unless `IF NOT EXISTS`).
- The extension itself is not considered to be within any schema: extension names are unqualified and must be unique database-wide. However, member objects can live in schemas.
- If the extension's control file specifies a `schema` parameter, it cannot be overridden by a `SCHEMA` clause (an error is raised on conflict). With `CASCADE`, a conflicting `schema_name` is ignored for that extension but still used for dependencies that do not pin a schema.
- Loading an extension ordinarily requires the same privileges needed to create its component objects. For many extensions this means superuser privileges.
- **Trusted extensions (PG 18+)**: If the extension is marked `trusted` in its control file, any user with `CREATE` privilege on the current database can install it. The extension object is then owned by the calling user, but contained objects are owned by the bootstrap superuser (unless the script explicitly assigns them to the caller). This gives the caller the right to `DROP` the extension but not to modify individual member objects.
- `FROM` clause: obsolete. The `FROM old_version` clause for installing from an unpackaged (pre-9.1) state was removed long ago and is **not part of PostgreSQL 18.3 syntax**. Modern extensions are installed solely from their control file + script.
- The supporting files must already be installed on the server host before `CREATE EXTENSION` can run.
- Available extensions can be listed from the `pg_available_extensions` / `pg_available_extension_versions` system views.
- **Security caution**: Installing an extension as superuser requires trusting that the extension's author wrote the installation script securely. Trojan-horse objects in the `search_path` during script execution (the target schema or a dependency's schema) can compromise a carelessly-written script. Install unvetted extensions only into schemas where `CREATE` privilege has not been and will not be granted to untrusted users.

### Examples
```sql
-- Install hstore, placing its objects in schema addons
CREATE EXTENSION hstore SCHEMA addons;

-- Equivalent via search_path
SET search_path = addons;
CREATE EXTENSION hstore;

-- Install with dependencies, pinned to a specific version
CREATE EXTENSION postgis WITH SCHEMA gis VERSION '3.4.2' CASCADE;
```

---

## ALTER EXTENSION

**Purpose**: Change the definition of an installed extension

### Synopsis
```sql
ALTER EXTENSION name UPDATE [ TO new_version ]
ALTER EXTENSION name SET SCHEMA new_schema
ALTER EXTENSION name ADD member_object
ALTER EXTENSION name DROP member_object

where member_object is:

    ACCESS METHOD object_name |
    AGGREGATE aggregate_name ( aggregate_signature ) |
    CAST (source_type AS target_type) |
    COLLATION object_name |
    CONVERSION object_name |
    DOMAIN object_name |
    EVENT TRIGGER object_name |
    FOREIGN DATA WRAPPER object_name |
    FOREIGN TABLE object_name |
    FUNCTION function_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ] |
    MATERIALIZED VIEW object_name |
    OPERATOR operator_name (left_type, right_type) |
    OPERATOR CLASS object_name USING index_method |
    OPERATOR FAMILY object_name USING index_method |
    [ PROCEDURAL ] LANGUAGE object_name |
    PROCEDURE procedure_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ] |
    ROUTINE routine_name [ ( [ [ argmode ] [ argname ] argtype [, ...] ] ) ] |
    SCHEMA object_name |
    SEQUENCE object_name |
    SERVER object_name |
    TABLE object_name |
    TEXT SEARCH CONFIGURATION object_name |
    TEXT SEARCH DICTIONARY object_name |
    TEXT SEARCH PARSER object_name |
    TEXT SEARCH TEMPLATE object_name |
    TRANSFORM FOR type_name LANGUAGE lang_name |
    TYPE object_name |
    VIEW object_name

and aggregate_signature is:

    * |
    [ argmode ] [ argname ] argtype [ , ... ] |
    [ [ argmode ] [ argname ] argtype [ , ... ] ] ORDER BY [ argmode ]
        [ argname ] argtype [ , ... ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of an installed extension. |
| `UPDATE [TO new_version]` | Update the extension to a newer version. The extension must supply a suitable update script (or chain of scripts) from the current version to the requested one. If `new_version` is omitted, updates to the default version named in the control file. |
| `SET SCHEMA new_schema` | Move the extension's objects into another schema. The extension must be **relocatable** for this to succeed. |
| `ADD member_object` | Add an existing object to the extension (mainly used in extension update scripts). The object subsequently can only be dropped by dropping the extension. |
| `DROP member_object` | Disassociate a member object from the extension (the object itself is not dropped). Mainly used in extension update scripts. |
| `object_name` / `aggregate_name` / etc. | Name of the object to add/remove. Table, aggregate, domain, foreign-table, function, operator, operator class/family, procedure, routine, sequence, text-search object, type, and view names can be schema-qualified. |
| `argmode` | Argument mode: `IN`, `OUT`, `INOUT`, or `VARIADIC` (default `IN`). Only input arguments (`IN`/`INOUT`/`VARIADIC`) matter for identity. |
| `argtype` | Data type of a function/procedure/aggregate argument. |
| `left_type`/`right_type` | Operator argument types (use `NONE` for the missing argument of a prefix operator). |
| `PROCEDURAL` | Noise word. |

### Key Constraints
- You must own the extension to use `ALTER EXTENSION`. The `ADD`/`DROP` forms additionally require ownership of the added/dropped object.
- `UPDATE` requires the extension to supply a valid update script path from the installed version to the target version.
- `SET SCHEMA` requires the extension to be declared `relocatable` in its control file; otherwise it fails.
- Only `IN`/`INOUT`/`VARIADIC` arguments are consulted to identify functions/procedures/aggregates; `OUT` arguments and argument names are ignored for identity.

### Examples
```sql
-- Update hstore to version 2.0
ALTER EXTENSION hstore UPDATE TO '2.0';

-- Move hstore's objects into schema utils (extension must be relocatable)
ALTER EXTENSION hstore SET SCHEMA utils;

-- Add an existing function as a member of hstore
ALTER EXTENSION hstore ADD FUNCTION populate_record(anyelement, hstore);
```

---

## DROP EXTENSION

**Purpose**: Remove extensions from the database

### Synopsis
```sql
DROP EXTENSION [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the extension does not exist; issue a notice instead. |
| `name` | Name of an installed extension (multiple allowed). |
| `CASCADE` | Automatically drop objects that depend on the extension, and in turn all objects depending on those. |
| `RESTRICT` | Refuse to drop if any objects (other than the extension's own members and explicitly dependent routines) depend on it. This is the default. |

### Key Constraints
- Dropping an extension causes its member objects, and other explicitly dependent routines (registered via `ALTER ROUTINE ... DEPENDS ON EXTENSION`), to be dropped as well.
- You must own the extension to use `DROP EXTENSION`.
- With the default `RESTRICT`, the drop fails if any other objects depend on the extension (e.g., a table column of an `hstore` type). Use `CASCADE` to forcibly remove dependent objects.
- Multiple extensions can be dropped in a single statement.

### Examples
```sql
-- Remove hstore; fails if any of its objects are in use
DROP EXTENSION hstore;

-- Forcibly remove hstore and all dependent objects
DROP EXTENSION hstore CASCADE;

-- Remove several extensions at once, tolerating missing ones
DROP EXTENSION IF EXISTS hstore, btree_gist, pg_trgm;
```

---

## CREATE EVENT TRIGGER

**Purpose**: Define a new event trigger

### Synopsis
```sql
CREATE EVENT TRIGGER name
       ON event
       [ WHEN filter_variable IN (filter_value [, ... ]) [ AND ... ] ]
       EXECUTE { FUNCTION | PROCEDURE } function_name()
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name to give the new trigger; must be unique within the database. |
| `event` | Name of the event that triggers a call. Supported events: `ddl_command_start`, `ddl_command_end`, `table_rewrite`, and (PG 18+) `login`. See Section 38.1. |
| `filter_variable` | Variable used to filter events. Currently the only supported `filter_variable` is `TAG`. |
| `filter_value` | List of values for the associated `filter_variable` for which the trigger should fire. For `TAG`, this is a list of command tags (e.g., `'DROP FUNCTION'`). |
| `function_name` | User-supplied function taking no arguments and returning type `event_trigger`. |
| `FUNCTION` / `PROCEDURE` | Equivalent keywords in this syntax; the referenced object must in any case be a function (not a procedure). Use of `PROCEDURE` here is historical and deprecated. |

### Key Constraints
- Only superusers can create event triggers.
- The trigger function must be declared as taking **no arguments** and returning type `event_trigger`.
- **WHEN filter**: the only supported `filter_variable` is `TAG`; multiple `filter_variable IN (...)` clauses can be chained with `AND`.
- **Event semantics**:
  - `ddl_command_start` — fires before the execution of any DDL command (before permission checks).
  - `ddl_command_end` — fires after the DDL command completes (and its transaction commits, if committed).
  - `table_rewrite` — fires when a table rewrite is about to begin (e.g., from `ALTER TABLE` type changes).
  - `login` (PG 18+) — fires on client authentication.
- Event triggers are disabled in single-user mode (see `postgres`) and when `event_triggers` is set to `false`. If an erroneous event trigger disables the database so badly that you cannot even drop it, restart with `event_triggers = false` or in single-user mode to recover.
- The user who creates the event trigger becomes its owner.

### Examples
```sql
-- A function that aborts any DDL command
CREATE OR REPLACE FUNCTION abort_any_command()
    RETURNS event_trigger
    LANGUAGE plpgsql
    AS $$
BEGIN
    RAISE EXCEPTION 'command % is disabled', tg_tag;
END;
$$;

-- Fire it at the start of every DDL command
CREATE EVENT TRIGGER abort_ddl ON ddl_command_start
    EXECUTE FUNCTION abort_any_command();

-- Fire only for specific command tags
CREATE EVENT TRIGGER protect_ddl ON ddl_command_start
    WHEN TAG IN ('DROP TABLE', 'DROP FUNCTION')
    EXECUTE FUNCTION abort_any_command();
```

---

## ALTER EVENT TRIGGER

**Purpose**: Change the definition of an event trigger

### Synopsis
```sql
ALTER EVENT TRIGGER name DISABLE
ALTER EVENT TRIGGER name ENABLE [ REPLICA | ALWAYS ]
ALTER EVENT TRIGGER name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER EVENT TRIGGER name RENAME TO new_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of an existing event trigger to alter. |
| `DISABLE` | Disable the trigger; it remains known to the system but does not fire when its event occurs. |
| `ENABLE` | Enable the trigger (default firing behavior). |
| `ENABLE REPLICA` | Fire only when the session replication role is `replica`. |
| `ENABLE ALWAYS` | Fire regardless of the current session replication role. |
| `new_owner` | The new owner of the event trigger. |
| `new_name` | The new name for the event trigger. |

### Key Constraints
- You must be a **superuser** to alter an event trigger.
- A disabled event trigger is still known to the system but is not executed when its triggering event occurs.
- `ENABLE REPLICA` / `ENABLE ALWAYS` interact with `session_replication_role` — see also that GUC.
- `RENAME` and `OWNER TO` do not change firing behavior; only `DISABLE`/`ENABLE` do.

### Examples
```sql
-- Temporarily disable an event trigger
ALTER EVENT TRIGGER abort_ddl DISABLE;

-- Always fire, even on a replica
ALTER EVENT TRIGGER abort_ddl ENABLE ALWAYS;

-- Rename
ALTER EVENT TRIGGER abort_ddl RENAME TO no_ddl;
```

---

## DROP EVENT TRIGGER

**Purpose**: Remove an existing event trigger

### Synopsis
```sql
DROP EVENT TRIGGER [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the trigger does not exist; issue a notice instead. |
| `name` | Name of the event trigger to remove. |
| `CASCADE` | Automatically drop objects that depend on the trigger, and in turn all objects depending on those. |
| `RESTRICT` | Refuse to drop if any objects depend on it. This is the default. |

### Key Constraints
- The current user must be the owner of the event trigger to drop it.
- Event triggers are database-level objects; the name must be unique within the database.

### Examples
```sql
-- Destroy the trigger snitch
DROP EVENT TRIGGER snitch;

-- Tolerate a missing trigger
DROP EVENT TRIGGER IF EXISTS snitch;
```

---

## CREATE ACCESS METHOD

**Purpose**: Define a new access method

### Synopsis
```sql
CREATE ACCESS METHOD name
       TYPE access_method_type
       HANDLER handler_function
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the access method to create; must be unique within the database. |
| `access_method_type` | Type of access method. Only `TABLE` and `INDEX` are supported. |
| `handler_function` | Name (optionally schema-qualified) of a previously registered function representing the access method. Must take a single argument of type `internal`; return type must be `table_am_handler` for `TABLE` or `index_am_handler` for `INDEX`. |

### Key Constraints
- Only **superusers** can define new access methods.
- The access method name must be unique within the database.
- The handler function must be declared to take a single `internal` argument, with return type `table_am_handler` (table AM) or `index_am_handler` (index AM).
- The C-level API the handler must implement is described in Chapter 62 (Table AM Interface) and Chapter 63 (Index AM Interface).
- **Built-in index access methods (Chapter 65)** map to the following `am` names in `pg_am`:

| `am` name | Type | Description |
|-----------|------|-------------|
| `btree` | INDEX | B-tree — equality/range/sorting (default for most indexes) |
| `hash` | INDEX | Hash — equality only; cannot back UNIQUE constraints or be used as a partition key (PG18 requires equality support) |
| `gist` | INDEX | Generalized Search Tree — geometric, range, KNN, full-text |
| `spgist` | INDEX | Space-partitioned GiST — unbalanced trees for sparse data |
| `gin` | INDEX | Generalized Inverted Index — arrays, full-text, jsonb |
| `brin` | INDEX | Block Range Index — very large tables with correlated data |

- **Testing cross-reference**: The shared factor file `testing/factors/access-method.md` enumerates these six built-in methods as the value domain for the `access-method` factor, used by the `indexing`, `partitioning`, and `full-text-search` testing domains. When `CREATE ACCESS METHOD` is exercised in tests, the equivalence classes (e.g., EC3 `hash` cannot back `UNIQUE`, EC6 non-btree unique index as partition key requires equality support under PG18) should be considered against the new AM's capabilities.

### Examples
```sql
-- Define a custom index access method backed by handler heptree_handler
CREATE ACCESS METHOD heptree TYPE INDEX HANDLER heptree_handler;

-- Define a custom table access method
CREATE ACCESS METHOD heap2 TYPE TABLE HANDLER heap2_handler;
```

---

## ALTER ACCESS METHOD

**Purpose**: (Not a standalone command in PostgreSQL 18.3)

### Synopsis
PostgreSQL 18.3 does **not** provide an `ALTER ACCESS METHOD` statement. The attributes of an access method (name, type, handler) are fixed at creation time and cannot be altered in place.

To change an access method, drop and recreate it (`DROP ACCESS METHOD` + `CREATE ACCESS METHOD`), taking dependency cascades into account.

### Key Parameters
N/A — no sub-forms exist.

### Key Constraints
- There is no `ALTER ACCESS METHOD` in the SQL standard or in PostgreSQL 18.3.
- Renaming, retyping, or re-pointing the handler function all require drop + recreate.
- Dropping an access method with `CASCADE` will remove dependent operator classes, operator families, and indexes.

---

## DROP ACCESS METHOD

**Purpose**: Remove an existing access method

### Synopsis
```sql
DROP ACCESS METHOD [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not error if the access method does not exist; issue a notice instead. |
| `name` | Name of an existing access method. |
| `CASCADE` | Automatically drop objects that depend on the access method (operator classes, operator families, indexes), and in turn all objects depending on those. |
| `RESTRICT` | Refuse to drop if any objects depend on it. This is the default. |

### Key Constraints
- Only **superusers** can drop access methods.
- `CASCADE` will remove operator classes, operator families, and indexes that use this access method — use with care on built-in AMs (would drop all `btree` indexes, etc.).
- Built-in access methods (`btree`, `hash`, `gist`, `spgist`, `gin`, `brin`) can technically be dropped but doing so is almost never intended and will break the server's indexing capabilities.

### Examples
```sql
-- Drop a custom access method
DROP ACCESS METHOD heptree;

-- Forcibly remove it and any dependent operator classes/indexes
DROP ACCESS METHOD heptree CASCADE;
```

---

## CREATE LANGUAGE

**Purpose**: Define a new procedural language

### Synopsis
```sql
CREATE [ OR REPLACE ] [ TRUSTED ] [ PROCEDURAL ] LANGUAGE name
       HANDLER call_handler [ INLINE inline_handler ]
       [ VALIDATOR valfunction ]

CREATE [ OR REPLACE ] [ TRUSTED ] [ PROCEDURAL ] LANGUAGE name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `OR REPLACE` | If the language already exists, update its parameters (handler/inline/validator/trusted) without changing ownership or permissions; existing functions are assumed still valid. |
| `TRUSTED` | Declares that the language does not grant access to data the user would not otherwise have. If omitted, only superusers can use the language to create new functions. |
| `PROCEDURAL` | Noise word. |
| `name` | Name of the new procedural language; must be unique among languages in the database. |
| `HANDLER call_handler` | Previously registered function that executes the language's functions. Must be written in C (version-1 call convention), take no arguments, and return type `language_handler` (a placeholder type identifying it as a call handler). |
| `INLINE inline_handler` | Previously registered function that executes an anonymous code block (`DO`) in this language. Must take one `internal` argument (the `DO` command's internal representation) and typically return `void`; return value is ignored. If omitted, the language does not support `DO` blocks. |
| `VALIDATOR valfunction` | Previously registered function called when a new function in the language is created, to validate it. Must take one `oid` argument (the to-be-created function's OID) and typically return `void`. Should signal errors via `ereport()`. If omitted, new functions are not validated at creation time. |

### Key Constraints
- **TRUSTED vs UNTRUSTED**: A `TRUSTED` language does not grant access to data the user would not otherwise have, so non-superusers may create functions in it. An untrusted language (no `TRUSTED` keyword) can only be used by superusers to create new functions. By default, `USAGE` on trusted languages is granted to `PUBLIC`.
- Registering a new language or changing an existing language's parameters requires PostgreSQL **superuser** privilege. After creation, ownership may be transferred to a non-superuser (who may then drop it, rename it, change permissions, or reassign ownership). Do **not** transfer ownership of the underlying C handler functions to a non-superuser — that creates a privilege-escalation path.
- The handler (`HANDLER`) function must be written in C with the version-1 call convention and return `language_handler`.
- `INLINE` handler must take one `internal` argument; `VALIDATOR` must take one `oid` argument.
- **Built-in**: `plpgsql` is the built-in trusted procedural language, packaged as an extension (`CREATE EXTENSION plpgsql;`). Most procedural languages since 9.1 are packaged as extensions; the handler-less second form of `CREATE LANGUAGE` is obsolete and interpreted as `CREATE EXTENSION` for backward compatibility with old dump files.
- Procedural languages are local to individual databases. Installing a language into `template1` makes it available in all subsequently-created databases.
- System catalog `pg_language` (Section 52.29) records installed languages; `\dL` in psql lists them.

### Examples
```sql
-- Minimal sequence for creating a new procedural language
CREATE FUNCTION plsample_call_handler() RETURNS language_handler
       AS '$libdir/plsample'
       LANGUAGE C;

CREATE LANGUAGE plsample
       HANDLER plsample_call_handler;

-- The conventional (extension-packaged) install path
CREATE EXTENSION plsample;

-- Trusted language with inline DO support and a validator
CREATE TRUSTED LANGUAGE plfoo
       HANDLER plfoo_handler
       INLINE plfoo_inline_handler
       VALIDATOR plfoo_validator;
```

---

## ALTER LANGUAGE

**Purpose**: Change the definition of a procedural language

### Synopsis
```sql
ALTER [ PROCEDURAL ] LANGUAGE name RENAME TO new_name
ALTER [ PROCEDURAL ] LANGUAGE name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of a language. |
| `new_name` | The new name of the language. |
| `new_owner` | The new owner of the language. |
| `PROCEDURAL` | Noise word. |

### Key Constraints
- `ALTER LANGUAGE` only supports `RENAME` and `OWNER TO`; it cannot change the handler, inline handler, validator, or trusted flag (use `CREATE OR REPLACE LANGUAGE` for that).
- You must be a **superuser or the owner of the language** to use `ALTER LANGUAGE`.
- For `OWNER TO`, the new owner must be a role you can `SET ROLE` to (unless you are a superuser).
- There is no `ALTER LANGUAGE` statement in the SQL standard.

### Examples
```sql
-- Rename a procedural language
ALTER LANGUAGE plsample RENAME TO plnew;

-- Change ownership
ALTER LANGUAGE plsample OWNER TO app_dev;
```

---

## DROP LANGUAGE

**Purpose**: Remove the definition of a previously registered procedural language

### Synopsis
```sql
DROP [ PROCEDURAL ] LANGUAGE [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `PROCEDURAL` | Noise word. |
| `IF EXISTS` | Do not error if the language does not exist; issue a notice instead. |
| `name` | Name of an existing procedural language. |
| `CASCADE` | Automatically drop objects that depend on the language (e.g., functions written in it), and in turn all objects depending on those. |
| `RESTRICT` | Refuse to drop the language if any objects depend on it. This is the default. |

### Key Constraints
- You must be a **superuser or the owner of the language** to use `DROP LANGUAGE`.
- **Note**: Since PostgreSQL 9.1, most procedural languages are packaged as extensions and should be removed with `DROP EXTENSION` rather than `DROP LANGUAGE`.
- `CASCADE` will drop all functions written in the language — typically destructive; the default `RESTRICT` protects against this.
- There is no `DROP LANGUAGE` statement in the SQL standard.

### Examples
```sql
-- Remove the procedural language plsample (fails if functions use it)
DROP LANGUAGE plsample;

-- Forcibly remove it and all functions written in it
DROP LANGUAGE plsample CASCADE;

-- Tolerate a missing language
DROP LANGUAGE IF EXISTS plsample;
```

---

## ALTER LARGE OBJECT

**Purpose**: Change the definition of a large object

### Synopsis
```sql
ALTER LARGE OBJECT large_object_oid OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `large_object_oid` | OID of the large object to be altered. |
| `new_owner` | The new owner of the large object. |

### Key Constraints
- The **only** supported operation is changing the owner (`OWNER TO`). No other alteration is possible via this command.
- You must **own the large object** to use `ALTER LARGE OBJECT`. To alter the owner, you must additionally be able to `SET ROLE` to the new owning role. A superuser can alter any large object regardless.
- Large objects are stored in the `pg_largeobject` system catalog (a shared relation holding the data pages, each page up to `LOBLKSIZE` = 2KB). Per-object metadata (owner, ACLs) lives in `pg_largeobject_metadata`.
- **Maximum size**: a single large object can be up to approximately **4 TB** (`2^32 - 1` bytes of content, i.e., the maximum `bytea`/large-object payload size), since large object content is addressed by a 32-bit integer (number of `LOBLKSIZE` pages).
- There is no `CREATE LARGE OBJECT` DDL — large objects are created with the client-side `lo_create()` / `lo_import()` functions in `libpq` or the SQL function `lo_create(oid)`. `ALTER LARGE OBJECT` is the only DDL that operates on them.
- There is no `ALTER LARGE OBJECT` statement in the SQL standard.

### Examples
```sql
-- Transfer ownership of large object OID 12345 to role app_owner
ALTER LARGE OBJECT 12345 OWNER TO app_owner;

-- Transfer to the current user
ALTER LARGE OBJECT 12345 OWNER TO CURRENT_USER;
```
