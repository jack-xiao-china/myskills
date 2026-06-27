# Procedural Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-call.html

---

## CALL

**Purpose**: Invoke a procedure

### Synopsis
```sql
CALL name ( [ argument ] [, ...] )
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name (optionally schema-qualified) of the procedure |
| `argument` | Argument expression for the procedure call; may use `name => value` named notation (same as function calls) |

### Key Constraints
- Executes a **PROCEDURE**, not a FUNCTION. To call a function, use `SELECT` instead.
- User must have `EXECUTE` privilege on the procedure.
- Arguments must be supplied for **all** procedure parameters that lack defaults, **including OUT parameters**. However, arguments matching OUT parameters are not evaluated, so it is customary to write `NULL` for them (writing other values may cause compatibility problems with future PostgreSQL versions).
- If the procedure has any **output parameters**, a result row will be returned containing the values of those parameters; otherwise CALL returns no rows.
- **Transaction control**: If `CALL` is executed inside a transaction block, the called procedure **cannot** execute transaction control statements (COMMIT/ROLLBACK). Transaction control statements inside a procedure are only allowed when `CALL` is executed in its own (auto-commit) transaction.
- PL/pgSQL handles OUT parameters in CALL commands differently from the SQL standard; see Section 41.6.3 of the docs.

### CALL vs SELECT func()
| Aspect | CALL (procedure) | SELECT func() (function) |
|--------|------------------|--------------------------|
| Object | PROCEDURE | FUNCTION |
| Return | No return value; may return OUT/INOUT params as a row | Returns a value/result set |
| Transaction control | Allowed (COMMIT/ROLLBACK) when run in own transaction | Not allowed inside a function |
| SQL standard | SQL standard | SQL standard |

### Examples
```sql
-- Invoke a no-argument procedure
CALL do_db_maintenance();

-- Invoke a procedure with OUT parameters (NULL placeholder for OUT args)
CALL tp1(17, 100.0, NULL);
```

### Compatibility
`CALL` conforms to the SQL standard, except for the handling of output parameters. The standard says that users should write variables to receive the values of output parameters.

### See Also
- `CREATE PROCEDURE`
- `testing/mvcc-concurrency.md` — procedure-internal transaction control and visibility interactions

---

## DO

**Purpose**: Execute an anonymous code block

### Synopsis
```sql
DO [ LANGUAGE lang_name ] code
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `code` | Procedural language code to be executed; must be a string literal (dollar-quoting recommended), same as in `CREATE FUNCTION` |
| `lang_name` | Name of the procedural language the code is written in; if omitted, default is `plpgsql` |

### Key Constraints
- Executes a **transient anonymous function** with **no parameters**, returning `void`. Parsed and executed a single time (one-shot).
- The optional `LANGUAGE` clause can be written either **before or after** the code block.
- The procedural language must already be installed into the current database via `CREATE EXTENSION`. `plpgsql` is installed by default; other languages are not.
- User must have `USAGE` privilege on the procedural language, or be a superuser if the language is untrusted (same requirement as creating a function in that language).
- **Transaction control**: If `DO` is executed inside a transaction block, the procedure code **cannot** execute transaction control statements (COMMIT/ROLLBACK). Transaction control statements are only allowed when `DO` is executed in its own transaction.
- Commonly used for one-time administrative scripts (e.g., grant privileges to many objects, run ad-hoc maintenance).

### Examples
```sql
-- Grant all privileges on all views in schema public to role webuser
DO $$
DECLARE r record;
BEGIN
    FOR r IN SELECT table_schema, table_name FROM information_schema.tables
             WHERE table_type = 'VIEW' AND table_schema = 'public'
    LOOP
        EXECUTE 'GRANT ALL ON ' || quote_ident(r.table_schema) || '.'
                || quote_ident(r.table_name) || ' TO webuser';
    END LOOP;
END
$$;

-- Anonymous block with explicit language
DO LANGUAGE plpgsql $$
BEGIN
    PERFORM 1 FROM accounts WHERE balance < 0;
    IF FOUND THEN
        RAISE NOTICE 'Negative balances detected';
    END IF;
END
$$;
```

### Compatibility
There is no `DO` statement in the SQL standard; it is a PostgreSQL extension.

### See Also
- `CREATE LANGUAGE`
- `testing/mvcc-concurrency.md` — transaction control inside anonymous code blocks

---

## Cross-Reference Notes

- **CALL vs DO**: `CALL` invokes a named, persistent PROCEDURE object (created with `CREATE PROCEDURE`); `DO` runs an inline anonymous code block with no persisted definition. Both can execute transaction control statements **only when run in their own transaction** (not inside an explicit `BEGIN ... COMMIT` block).
- **Procedure vs Function (transaction control)**: A PROCEDURE (called via `CALL`) may issue `COMMIT`/`ROLLBACK` internally; a FUNCTION (called via `SELECT`) may not. This is the central reason procedures exist separately from functions in PostgreSQL.
- **MVCC / concurrency interaction**: When a procedure or `DO` block issues `COMMIT`/`ROLLBACK`, snapshot visibility resets at each statement boundary. See `testing/mvcc-concurrency.md` for details on how intra-procedure transaction control affects snapshot isolation and concurrent visibility.
