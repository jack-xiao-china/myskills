# Prepared Statement Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-prepare.html

---

## DEALLOCATE

**Purpose**: Deallocate a previously prepared SQL statement

### Synopsis
```sql
DEALLOCATE [ PREPARE ] { name | ALL }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `PREPARE` | Optional key word, ignored (accepted for compatibility) |
| `name` | Name of the prepared statement to deallocate |
| `ALL` | Deallocate all prepared statements in the session |

### Key Constraints
- Prepared statements are session-scoped: they are forgotten when the session ends, so `DEALLOCATE` only affects the current session (non-cross-session).
- If you do not explicitly deallocate a prepared statement, it is deallocated automatically when the session ends.
- `DEALLOCATE ALL` removes every prepared statement currently held by the session; useful for resetting planner cache state between test cases.
- The SQL standard includes a `DEALLOCATE` statement, but it is only for use in embedded SQL; PostgreSQL accepts it interactively.

### Examples
```sql
-- Deallocate a single named prepared statement
DEALLOCATE fooplan;

-- DEALLOCATE ALL: discard every prepared statement in the session
DEALLOCATE ALL;
```

---

## EXECUTE

**Purpose**: Execute a previously prepared statement

### Synopsis
```sql
EXECUTE name [ ( parameter [, ...] ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the prepared statement to execute |
| `parameter` | Actual value of a parameter; expression yielding a value compatible with the data type determined when the statement was prepared |

### Key Constraints
- The prepared statement must have been created by a `PREPARE` issued earlier in the **current session**; prepared statements do not survive across sessions.
- If `PREPARE` declared parameters, a compatible set of parameter values must be supplied to `EXECUTE`, or an error is raised. The **number of parameters must match** and each value must be compatible with the inferred/explicit data type.
- PostgreSQL uses a positional parameter list `(parameter, ...)` — there is no `USING` clause (unlike some other DBMSs). Parameter values are bound positionally to `$1, $2, ...` placeholders in the prepared text.
- Prepared statements are **not overloaded** by parameter type or count; the statement name must be unique within a database session.
- The command tag returned by `EXECUTE` is that of the prepared statement (e.g. `INSERT 0 1`), not `EXECUTE`.
- A custom plan is generated for the specific parameter values supplied (see generic vs custom plan under PREPARE); re-planning may occur if object definitions or planner statistics changed since last use, or if `search_path` changed.

### Examples
```sql
-- Execute a prepared INSERT with four parameters
PREPARE fooplan (int, text, bool, numeric) AS
    INSERT INTO foo VALUES($1, $2, $3, $4);
EXECUTE fooplan(1, 'Hunter Valley', 't', 200.00);

-- Execute a prepared SELECT; second parameter type inferred from context
PREPARE usrrptplan (int) AS
    SELECT * FROM users u, logs l
     WHERE u.usrid = $1 AND u.usrid = l.usrid AND l.date = $2;
EXECUTE usrrptplan(1, current_date);

-- Inspect the plan chosen for a prepared statement
EXPLAIN EXECUTE usrrptplan(1, current_date);
```

---

## PREPARE

**Purpose**: Prepare a statement for execution (create a server-side prepared statement)

### Synopsis
```sql
PREPARE name [ ( data_type [, ...] ) ] AS statement
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Arbitrary name for the prepared statement; must be unique within a session |
| `data_type` | Data type of a parameter; if unspecified or `unknown`, inferred from context where the parameter (`$1`, `$2`, ...) is first referenced |
| `statement` | Any `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, or `VALUES` statement |

### Key Constraints
- **Parameter type list**: a parenthesized list of parameter data types may optionally be supplied. When a parameter's type is not specified (or is declared `unknown`), it is inferred from the context in which `$n` is first referenced; if it cannot be inferred, the prepare fails. Inference can be forced by casting the placeholder, e.g. `$1::integer`.
- **Plan cache**: when `PREPARE` is executed, the statement is parsed, analyzed, and rewritten. Planning and execution happen later at `EXECUTE` time, so repetitive parse/analysis work is avoided while the plan can still depend on actual parameter values.
- **Session scope**: prepared statements only last for the duration of the current database session. They are forgotten at session end, cannot be shared across simultaneous clients, and must be recreated per session. Each client may create its own.
- PostgreSQL forces **re-analysis and re-planning** before reuse whenever database objects referenced in the statement have undergone definitional (DDL) changes, their planner statistics have been updated, or `search_path` has changed since the previous use. This makes a prepared statement semantically almost equivalent to re-submitting the same query text.
- All prepared statements available in the session are visible via the `pg_prepared_statements` system view.
- The SQL standard includes a `PREPARE` statement for embedded SQL only; PostgreSQL's syntax differs and is available interactively.

### Generic vs Custom Plan
A prepared statement can be executed with either a **generic plan** or a **custom plan**:

| Plan kind | Behavior |
|-----------|----------|
| Generic plan | Same across all executions; avoids planning overhead; contains parameter symbols `$n` |
| Custom plan | Generated for a specific execution using the parameter values supplied; can be much more efficient when the planner can exploit knowledge of the values |

- If the prepared statement has **no parameters**, a generic plan is always used.
- Default (`plan_cache_mode = auto`): the first **five** executions use custom plans and their average estimated cost is computed; then a generic plan is built and its estimated cost is compared to the average custom-plan cost. Subsequent executions use the generic plan unless its cost is so much higher that re-planning seems preferable.
- Override with `plan_cache_mode = force_generic_plan` or `force_custom_plan`; useful when the generic plan's cost estimate is badly off.
- Inspect which plan is in use with `EXPLAIN EXECUTE name(parameter_values)` — a generic plan shows `$n` symbols, a custom plan shows substituted values. `EXPLAIN (GENERIC_PLAN)` can display a generic plan for a parameterized query without `PREPARE`.

### Examples
```sql
-- Prepared INSERT with explicit parameter types
PREPARE fooplan (int, text, bool, numeric) AS
    INSERT INTO foo VALUES($1, $2, $3, $4);
EXECUTE fooplan(1, 'Hunter Valley', 't', 200.00);
DEALLOCATE fooplan;

-- Prepared SELECT; second parameter type inferred from $2 context
PREPARE usrrptplan (int) AS
    SELECT * FROM users u, logs l
     WHERE u.usrid = $1 AND u.usrid = l.usrid AND l.date = $2;
EXECUTE usrrptplan(1, current_date);

-- Force a generic plan to inspect it
SET plan_cache_mode = force_generic_plan;
EXPLAIN EXECUTE usrrptplan(1, current_date);

-- Show a generic plan for a parameterized query without PREPARE
EXPLAIN (GENERIC_PLAN)
    SELECT sum(bar) FROM test
     WHERE id > $1::integer AND id < $2::integer;
```

---

## Prepared Statement Lifecycle

| Stage | Command | Effect |
|-------|---------|--------|
| Create | `PREPARE name [(types)] AS stmt` | Parse + analyze + rewrite; store server-side |
| Execute | `EXECUTE name [(params)]` | Plan (generic or custom) + execute |
| Inspect | `EXPLAIN EXECUTE name(params)` | Show plan actually chosen |
| Release one | `DEALLOCATE name` | Drop named prepared statement |
| Release all | `DEALLOCATE ALL` | Drop every prepared statement in session |
| Auto cleanup | (session end) | All prepared statements forgotten |

---

## Cross-References

- `EXECUTE`, `PREPARE`, `DEALLOCATE` — see command sections above.
- `EXPLAIN (GENERIC_PLAN)` — display a generic plan for a parameterized query; cannot be combined with `ANALYZE`.
- `plan_cache_mode` (`auto` / `force_generic_plan` / `force_custom_plan`) — controls plan selection for parameterized prepared statements.
- `pg_prepared_statements` system view — lists all prepared statements in the session.
- `testing/domains/parallel-query.md` — **extended-protocol × non-zero fetch count**: under the extended query protocol, a non-zero fetch count suppresses parallel query (the executor runs in per-portal fetch chunks). A prepared statement executed via the extended protocol with cursored fetch therefore interacts with parallelism: the planner may still choose a generic/custom plan, but the executor honors the fetch-count gating. When testing parallel-query regressions, run `EXECUTE` both via simple protocol and via extended-protocol with `FETCH n` to cover both code paths.
- `transaction-control.md` — `PREPARE TRANSACTION` (two-phase commit) is unrelated to SQL prepared statements despite the shared `PREPARE` keyword; see that reference for two-phase commit semantics.
