# Relation DDL Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-<cmd>.html

Covers views, materialized views, and sequences. For tables proper see `table-definition.md`;
for indexes on materialized views see `index-definition.md`; for partitioned base relations
underlying views/MVs see `testing/domains/partitioning.md`.

---

## CREATE VIEW

**Purpose**: Define a new view (a stored query; not physically materialized)

### Synopsis
```sql
CREATE [ OR REPLACE ] [ TEMP | TEMPORARY ] [ RECURSIVE ] VIEW name [ ( column_name [, ...] ) ]
    [ WITH ( view_option_name [= view_option_value] [, ... ] ) ]
    AS query
    [ WITH [ CASCADED | LOCAL ] CHECK OPTION ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `OR REPLACE` | Replace existing view of same name (must keep same columns in same order/types; may add new columns at the end) |
| `TEMP`/`TEMPORARY` | Session-scoped view, auto-dropped at session end; cannot be schema-qualified |
| `RECURSIVE` | Equivalent to wrapping query in `WITH RECURSIVE name (columns) AS (...) SELECT ... FROM name`; a column name list is required |
| `name` | View name (optionally schema-qualified); must be unique among all relations in the schema |
| `column_name` | Optional explicit column-name list overriding the query's output names |
| `WITH ( ... )` | View options (see below) |
| `query` | `SELECT` or `VALUES` providing the columns/rows of the view |
| `WITH CHECK OPTION` | Validate that `INSERT`/`UPDATE`/`MERGE` rows remain visible through the view |

### View Options (`WITH`)
| Option | Type | Description |
|--------|------|-------------|
| `check_option` | enum (`local`/`cascaded`) | Equivalent to `WITH [ CASCADED \| LOCAL ] CHECK OPTION` |
| `security_barrier` | boolean | Use if the view provides row-level security; forces view WHERE/LEAKPROOF predicates to be evaluated before user predicates |
| `security_invoker` | boolean | If true, underlying base relations are checked against the privileges of the querying user (not the view owner); also affects RLS policy application |

### Key Constraints
- **CHECK OPTION scopes**:
  - `LOCAL` — checks only conditions defined directly in this view (not underlying base views, unless they also specify CHECK OPTION).
  - `CASCADED` — checks this view plus all underlying base views (default when neither is specified).
  - CHECK OPTION may **not** be used with `RECURSIVE` views.
  - CHECK OPTION is only supported on automatically updatable views without `INSTEAD OF` triggers or `INSTEAD` rules. A cascaded check does **not** cascade into a trigger-updatable base view; check options defined directly on a trigger-updatable view are ignored. If any base relation has an `INSTEAD` rule that rewrites the INSERT/UPDATE, all check options are ignored in the rewritten query.
- **CREATE OR REPLACE VIEW semantics**: only the defining SELECT rule, `WITH (...)` parameters, and CHECK OPTION change. Ownership, permissions, and non-SELECT rules stay unchanged. You must own the view (or be a member of the owning role) to replace it. The new query must produce the same column names, order, and types; additional columns may be appended only at the end of the list.
- **security_invoker** is **not** equivalent to a `SECURITY DEFINER` function. Functions in the view run under their own SECURITY INVOKER/DEFINER rules; `CURRENT_USER` called in a view always returns the invoking user, not the view owner, regardless of `security_invoker`. A security_invoker view always checks its underlying base relations with the current user's privileges, even when accessed from a non-`security_invoker` view.
- **Automatically updatable views** must satisfy all of:
  - Exactly one FROM-list entry, which is a table or another updatable view.
  - No top-level `WITH`, `DISTINCT`, `GROUP BY`, `HAVING`, `LIMIT`, or `OFFSET`.
  - No top-level set operations (`UNION`/`INTERSECT`/`EXCEPT`).
  - Select list has no aggregates, window functions, or set-returning functions.
  - Columns that are simple references to updatable base columns are updatable; computed columns are read-only.
- `INSERT ... ON CONFLICT UPDATE` is fully supported on automatically updatable views. `MERGE` is **not** supported on relations with rules.
- The creator needs `USAGE` on every schema referenced in the view query (lookup happens at create/replace time only). View users need `USAGE` only on the schema containing the view — even for security_invoker views.

### Examples
```sql
-- Simple view
CREATE VIEW comedies AS SELECT * FROM films WHERE kind = 'Comedy';

-- LOCAL CHECK OPTION: rejects rows not matching this view's WHERE,
-- but does not verify the underlying comedies view's kind condition.
CREATE VIEW universal_comedies AS
    SELECT * FROM comedies WHERE classification = 'U'
    WITH LOCAL CHECK OPTION;

-- CASCADED CHECK OPTION: checks both this view's and underlying views' conditions.
CREATE VIEW pg_comedies AS
    SELECT * FROM comedies WHERE classification = 'PG'
    WITH CASCADED CHECK OPTION;

-- Mix of updatable (f.*) and read-only computed columns.
CREATE VIEW comedies AS
    SELECT f.*,
           country_code_to_name(f.country_code) AS country,
           (SELECT avg(r.rating) FROM user_ratings r WHERE r.film_id = f.id) AS avg_rating
    FROM films f WHERE f.kind = 'Comedy';

-- Recursive view (numbers 1..100). Self-reference must NOT be schema-qualified.
CREATE RECURSIVE VIEW public.nums_1_100 (n) AS
    VALUES (1)
    UNION ALL
    SELECT n+1 FROM nums_1_100 WHERE n < 100;

-- Set a default on a view column (takes precedence over base-table defaults).
CREATE TABLE base_table (id int, ts timestamptz);
CREATE VIEW a_view AS SELECT * FROM base_table;
ALTER VIEW a_view ALTER COLUMN ts SET DEFAULT now();
```

---

## ALTER VIEW

**Purpose**: Change auxiliary properties of a view (NOT the defining query — use `CREATE OR REPLACE VIEW` for that)

### Synopsis
```sql
ALTER VIEW [ IF EXISTS ] name ALTER [ COLUMN ] column_name SET DEFAULT expression
ALTER VIEW [ IF EXISTS ] name ALTER [ COLUMN ] column_name DROP DEFAULT
ALTER VIEW [ IF EXISTS ] name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER VIEW [ IF EXISTS ] name RENAME [ COLUMN ] column_name TO new_column_name
ALTER VIEW [ IF EXISTS ] name RENAME TO new_name
ALTER VIEW [ IF EXISTS ] name SET SCHEMA new_schema
ALTER VIEW [ IF EXISTS ] name SET ( view_option_name [= view_option_value] [, ... ] )
ALTER VIEW [ IF EXISTS ] name RESET ( view_option_name [, ... ] )
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Issue a notice (not an error) if the view does not exist |
| `SET/DROP DEFAULT` | Set/remove a column default; substituted into INSERT/UPDATE before rules/triggers, so it overrides base-relation defaults |
| `SET (...)` / `RESET (...)` | Change view options: `check_option`, `security_barrier`, `security_invoker` |

### Key Constraints
- You must own the view. To change schema you also need `CREATE` on the new schema. To change owner you must be able to `SET ROLE` to the new owner, and that role must have `CREATE` on the view's schema. Superusers bypass these checks.
- `ALTER TABLE` may also be used with views for historical reasons, but only the variants equivalent to the forms above are allowed.

### Examples
```sql
ALTER VIEW foo RENAME TO bar;
ALTER VIEW a_view ALTER COLUMN ts SET DEFAULT now();
ALTER VIEW myview SET (security_invoker = true);
ALTER VIEW myview RESET (security_barrier);
```

---

## DROP VIEW

**Purpose**: Remove a view

### Synopsis
```sql
DROP VIEW [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Notice (not error) if the view does not exist |
| `name` | View name (optionally schema-qualified) |
| `CASCADE` | Automatically drop dependent objects (e.g. other views) |
| `RESTRICT` | Refuse if dependents exist (default) |

### Key Constraints
- You must be the owner of the view.
- SQL standard allows only one view per command; `IF EXISTS` is a PostgreSQL extension.

### Examples
```sql
DROP VIEW kinds;
DROP VIEW IF EXISTS comedies, universal_comedies CASCADE;
```

---

## CREATE MATERIALIZED VIEW

**Purpose**: Define a materialized view — a query result stored as a table that can be refreshed on demand

### Synopsis
```sql
CREATE MATERIALIZED VIEW [ IF NOT EXISTS ] table_name [ (column_name [, ...] ) ]
    [ USING method ]
    [ WITH ( storage_parameter [= value] [, ... ] ) ]
    [ TABLESPACE tablespace_name ]
    AS query
    [ WITH [ NO ] DATA ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF NOT EXISTS` | Notice (not error) if a relation of the same name already exists; no guarantee the existing object matches |
| `table_name` | MV name (optionally schema-qualified); must be unique among all relations in the schema |
| `column_name` | Optional explicit column names (else taken from the query) |
| `USING method` | Table access method (type TABLE); defaults to `default_table_access_method` |
| `WITH ( storage_parameter ... )` | All storage parameters supported by `CREATE TABLE` are supported here |
| `TABLESPACE` | Tablespace for the MV; defaults to `default_tablespace` |
| `query` | `SELECT`, `TABLE`, or `VALUES`. Runs in a security-restricted operation; `search_path` is temporarily `pg_catalog, pg_temp` |
| `WITH DATA` | Populate immediately (default) |
| `WITH NO DATA` | Do not populate; the MV is flagged unscannable and cannot be queried until `REFRESH MATERIALIZED VIEW` is run |

### Key Constraints
- **No temporary materialized views** — unlike `CREATE VIEW`/`CREATE TABLE`, the `TEMPORARY`/`TEMP` and `UNLOGGED` keywords are not accepted.
- Requires `CREATE` privilege on the target schema.
- Records the defining query so the MV can be refreshed later (the difference from `CREATE TABLE AS`).
- **populate-on-creation**: with `WITH NO DATA` the MV is marked unscannable; any SELECT against it errors until refreshed.
- **REFRESH strategy**: refresh later via `REFRESH MATERIALIZED VIEW` (default full refresh, or `CONCURRENTLY` if a suitable unique index exists — see below). To support concurrent refresh, create at least one `UNIQUE` index on the MV after creation.
- The defining query's `ORDER BY` is honored on initial population but is **not** guaranteed to be preserved by later `REFRESH` operations.
- Storage parameters, access method, and tablespace behave like a regular table; see `table-definition.md`. For indexing an MV (including the unique index required for `CONCURRENTLY` refresh), see `index-definition.md`.

### Examples
```sql
-- Populate immediately.
CREATE MATERIALIZED VIEW order_summary AS
    SELECT order_id, sum(quantity) AS qty
    FROM orders GROUP BY order_id;

-- Defer population; create a unique index, then refresh concurrently.
CREATE MATERIALIZED VIEW order_summary AS
    SELECT order_id, sum(quantity) AS qty
    FROM orders GROUP BY order_id
    WITH NO DATA;
CREATE UNIQUE INDEX order_summary_order_id_idx ON order_summary (order_id);
REFRESH MATERIALIZED VIEW CONCURRENTLY order_summary;
```

---

## ALTER MATERIALIZED VIEW

**Purpose**: Change auxiliary properties of an existing materialized view

### Synopsis
```sql
ALTER MATERIALIZED VIEW [ IF EXISTS ] name action [, ... ]
ALTER MATERIALIZED VIEW name [ NO ] DEPENDS ON EXTENSION extension_name
ALTER MATERIALIZED VIEW [ IF EXISTS ] name RENAME [ COLUMN ] column_name TO new_column_name
ALTER MATERIALIZED VIEW [ IF EXISTS ] name RENAME TO new_name
ALTER MATERIALIZED VIEW [ IF EXISTS ] name SET SCHEMA new_schema
ALTER MATERIALIZED VIEW ALL IN TABLESPACE name [ OWNED BY role_name [, ... ] ]
    SET TABLESPACE new_tablespace [ NOWAIT ]
```

### Actions
```sql
ALTER [ COLUMN ] column_name SET STATISTICS integer
ALTER [ COLUMN ] column_name SET ( attribute_option = value [, ... ] )
ALTER [ COLUMN ] column_name RESET ( attribute_option [, ... ] )
ALTER [ COLUMN ] column_name SET STORAGE { PLAIN | EXTERNAL | EXTENDED | MAIN | DEFAULT }
ALTER [ COLUMN ] column_name SET COMPRESSION compression_method
CLUSTER ON index_name
SET WITHOUT CLUSTER
SET ACCESS METHOD new_access_method
SET TABLESPACE new_tablespace
SET ( storage_parameter [= value] [, ... ] )
RESET ( storage_parameter [, ... ] )
OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Notice (not error) if the MV does not exist |
| `[ NO ] DEPENDS ON EXTENSION` | Mark the MV as (un)dependent on an extension; dependent MVs are auto-dropped when the extension is dropped |
| action | A subset of `ALTER TABLE` actions with the same semantics (see `table-definition.md`) |

### Key Constraints
- You must own the MV. Schema change requires `CREATE` on the new schema. Owner change requires `SET ROLE` capability and the new owner must have `CREATE` on the MV's schema (superusers bypass).
- The available actions are a **subset** of `ALTER TABLE` actions — they do not include changing the defining query. To change the query, drop and recreate (or `REFRESH`).
- `ALTER MATERIALIZED VIEW ALL IN TABLESPACE ...` is the bulk-move form for relocating MVs between tablespaces.

### Examples
```sql
ALTER MATERIALIZED VIEW foo RENAME TO bar;
ALTER MATERIALIZED VIEW order_summary SET (autovacuum_enabled = true);
ALTER MATERIALIZED VIEW order_summary CLUSTER ON order_summary_order_id_idx;
```

---

## DROP MATERIALIZED VIEW

**Purpose**: Remove a materialized view

### Synopsis
```sql
DROP MATERIALIZED VIEW [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Notice (not error) if the MV does not exist |
| `name` | MV name (optionally schema-qualified) |
| `CASCADE` | Drop dependent objects (other MVs, regular views) recursively |
| `RESTRICT` | Refuse if dependents exist (default) |

### Key Constraints
- You must be the owner of the MV (or a superuser).
- PostgreSQL extension (no SQL-standard equivalent).

### Examples
```sql
DROP MATERIALIZED VIEW order_summary;
DROP MATERIALIZED VIEW IF EXISTS annual_statistics_basis CASCADE;
```

---

## REFRESH MATERIALIZED VIEW

**Purpose**: Completely replace the contents of a materialized view by re-running its defining query

### Synopsis
```sql
REFRESH MATERIALIZED VIEW [ CONCURRENTLY ] name [ WITH [ NO ] DATA ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `CONCURRENTLY` | Refresh without blocking concurrent selects on the MV |
| `name` | MV name (optionally schema-qualified) |
| `WITH DATA` | Re-run the backing query and leave the MV scannable (default) |
| `WITH NO DATA` | Discard old contents; leave the MV unscannable and free its storage |

### Key Constraints
- Requires the `MAINTAIN` privilege on the MV.
- Old contents are always discarded.
- **CONCURRENTLY requirements** (all must hold):
  - At least one `UNIQUE` index exists on the MV that uses only column names (no expressions) and includes all rows (no `WHERE` clause) — i.e. not a partial or expression index.
  - The MV must already be populated (cannot concurrent-refresh an unscannable/never-populated MV).
  - `CONCURRENTLY` and `WITH NO DATA` are mutually exclusive.
  - Only one `REFRESH` at a time may run against any one MV, even with `CONCURRENTLY`.
- A non-concurrent refresh that affects many rows tends to use fewer resources and complete faster but blocks readers.
- While running, `search_path` is temporarily changed to `pg_catalog, pg_temp`.
- An `ORDER BY` in the defining query is **not** guaranteed to be preserved across a refresh.
- For MV indexes (incl. the unique index enabling `CONCURRENTLY`), see `index-definition.md`.

### Examples
```sql
-- Full refresh, leaves MV scannable.
REFRESH MATERIALIZED VIEW order_summary;

-- Discard contents and free storage; MV becomes unscannable.
REFRESH MATERIALIZED VIEW annual_statistics_basis WITH NO DATA;

-- Concurrent refresh (requires a suitable UNIQUE index).
REFRESH MATERIALIZED VIEW CONCURRENTLY order_summary;
```

---

## CREATE SEQUENCE

**Purpose**: Define a new sequence number generator (a special single-row table)

### Synopsis
```sql
CREATE [ { TEMPORARY | TEMP } | UNLOGGED ] SEQUENCE [ IF NOT EXISTS ] name [ AS data_type ]
    [ INCREMENT [ BY ] increment ]
    [ MINVALUE minvalue | NO MINVALUE ]
    [ MAXVALUE maxvalue | NO MAXVALUE ]
    [ [ NO ] CYCLE ]
    [ START [ WITH ] start ]
    [ CACHE cache ]
    [ OWNED BY { table_name.column_name | NONE } ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `TEMPORARY`/`TEMP` | Session-scoped; auto-dropped at session end; cannot be schema-qualified |
| `UNLOGGED` | Not WAL-logged, not crash-safe, not replicated to standbys. Intended for sequences backing unlogged identity/serial columns; offers negligible performance gain vs. logged sequences |
| `IF NOT EXISTS` | Notice (not error) if a relation of the same name already exists; no guarantee it is actually a sequence |
| `name` | Sequence name (optionally schema-qualified); must be unique among all relations in the schema |
| `AS data_type` | `smallint`, `integer`, or `bigint` (default). Determines default min/max |
| `INCREMENT BY` | Step added per call; positive = ascending, negative = descending (default 1) |
| `MINVALUE` / `NO MINVALUE` | Lower bound. Default ascending = 1; descending = min of data type |
| `MAXVALUE` / `NO MAXVALUE` | Upper bound. Default ascending = max of data type; descending = -1 |
| `CYCLE` / `NO CYCLE` | Whether to wrap around at the bound (default `NO CYCLE`). `CYCLE`: next value becomes min/max. `NO CYCLE`: `nextval` errors after the bound is reached |
| `START WITH` | Recorded start value (default: minvalue for ascending, maxvalue for descending). Does not affect the current value; only sets what `RESTART` uses |
| `CACHE` | Number of values preallocated in memory per session (min 1, default 1) |
| `OWNED BY` | Associate with a table column so the sequence is auto-dropped when that column/table is dropped. Table must share owner and schema with the sequence. `NONE` (default) = free-standing |

### Key Constraints
- Sequences are based on bigint arithmetic; the range cannot exceed 8-byte integer (`-9223372036854775808` to `9223372036854775807`), even when typed as `smallint`/`integer`.
- `nextval` and `setval` calls are **never rolled back** — sequences cannot provide gapless assignment. Gapless counters require table-level exclusive locking and are far more expensive.
- `CACHE > 1` with concurrent sessions: each session reserves a block, so values may be issued out of order across sessions, and allocated-but-unused values leave "holes" when a session ends. `CACHE = 1` is the only setting that guarantees strictly sequential `nextval` results.
- A `setval` on a cached sequence is not noticed by other sessions until they exhaust their cached blocks.
- **Identity/serial backing**: a sequence is the underlying generator for `GENERATED ... AS IDENTITY` columns and for `serial`/`bigserial`/`smallserial` types. See `table-definition.md` for the column-constraint grammar; see `testing/domains/partitioning.md` for sequence-backed identity columns on partitioned tables.
- `OWNED BY` is a PostgreSQL extension; the SQL standard uses `NEXT VALUE FOR`.
- Operate via functions `nextval`, `currval`, `setval` (Section 9.17). `SELECT * FROM name` inspects parameters/current state (`last_value` reflects the latest reserved value across all sessions).

### Examples
```sql
-- Ascending sequence starting at 101.
CREATE SEQUENCE serial START 101;
SELECT nextval('serial');  -- 101
SELECT nextval('serial');  -- 102

-- Use in an INSERT.
INSERT INTO distributors VALUES (nextval('serial'), 'nothing');

-- Reset after a COPY FROM.
BEGIN;
COPY distributors FROM 'input_file';
SELECT setval('serial', max(id)) FROM distributors;
END;

-- Descending sequence with cycle.
CREATE SEQUENCE desc_seq AS integer INCREMENT BY -1 MINVALUE -10 MAXVALUE 10 CYCLE;

-- Sequence owned by a column (auto-dropped with the column).
CREATE SEQUENCE orders_id_seq OWNED BY orders.id;
```

---

## ALTER SEQUENCE

**Purpose**: Change the parameters of an existing sequence generator

### Synopsis
```sql
ALTER SEQUENCE [ IF EXISTS ] name [ AS data_type ]
    [ INCREMENT [ BY ] increment ]
    [ MINVALUE minvalue | NO MINVALUE ]
    [ MAXVALUE maxvalue | NO MAXVALUE ]
    [ [ NO ] CYCLE ]
    [ START [ WITH ] start ]
    [ RESTART [ [ WITH ] restart ] ]
    [ CACHE cache ]
    [ OWNED BY { table_name.column_name | NONE } ]

ALTER SEQUENCE [ IF EXISTS ] name SET { LOGGED | UNLOGGED }
ALTER SEQUENCE [ IF EXISTS ] name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER SEQUENCE [ IF EXISTS ] name RENAME TO new_name
ALTER SEQUENCE [ IF EXISTS ] name SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Notice (not error) if the sequence does not exist |
| `AS data_type` | Change type to `smallint`/`integer`/`bigint`. Min/max auto-adjust only if they were previously at the old type's bounds (i.e. created with `NO MINVALUE`/`NO MAXVALUE`); otherwise preserved, unless new bounds are given. Error if preserved bounds don't fit the new type |
| `RESTART [ WITH restart ]` | Reset the current value (like `setval(..., is_called=false)`); next `nextval` returns the restart value. Bare `RESTART` uses the recorded `START WITH` value. **Transactional** — blocks concurrent `nextval`/`currval`/`lastval`/`setval`. Use `setval` instead for non-blocking resets |
| `START WITH` | Changes the recorded start value used by future `RESTART`; does not affect the current value |
| `SET { LOGGED \| UNLOGGED }` | Convert between logged and unlogged; cannot apply to a temporary sequence |
| `OWNED BY` | Replace any prior association; `NONE` makes the sequence free-standing |

### Key Constraints
- You must own the sequence; schema change requires `CREATE` on the new schema; owner change requires `SET ROLE` capability and the new owner needs `CREATE` on the sequence's schema (superusers bypass).
- `ALTER SEQUENCE` does **not** immediately affect `nextval` results in other backends that have preallocated (cached) values — they consume their cache first. The current backend is affected immediately.
- `ALTER SEQUENCE` does not change the `currval` status (since PostgreSQL 8.3).
- `ALTER SEQUENCE` blocks concurrent `nextval`/`currval`/`lastval`/`setval` calls.
- `AS`, `START WITH`, `OWNED BY`, `OWNER TO`, `RENAME TO`, `SET SCHEMA` are PostgreSQL extensions to the SQL standard.
- `ALTER TABLE` may also be used with sequences historically, but only the variants equivalent to the forms above are allowed.

### Examples
```sql
-- Restart at 105.
ALTER SEQUENCE serial RESTART WITH 105;

-- Change increment and ownership.
ALTER SEQUENCE serial INCREMENT BY 5 OWNED BY orders.id;

-- Convert an unlogged sequence (backing an unlogged table) to logged.
ALTER SEQUENCE serial SET LOGGED;
```

---

## DROP SEQUENCE

**Purpose**: Remove sequence number generator(s)

### Synopsis
```sql
DROP SEQUENCE [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Notice (not error) if the sequence does not exist |
| `name` | Sequence name (optionally schema-qualified) |
| `CASCADE` | Drop dependent objects recursively |
| `RESTRICT` | Refuse if dependents exist (default) |

### Key Constraints
- Only the owner or a superuser may drop a sequence.
- SQL standard allows only one sequence per command; `IF EXISTS` is a PostgreSQL extension.
- Dropping a sequence that backs an `IDENTITY`/`serial` column will fail unless the column is dropped first (or `CASCADE` is used), which is why `OWNED BY` is the preferred lifecycle hook.

### Examples
```sql
DROP SEQUENCE serial;
DROP SEQUENCE IF EXISTS orders_id_seq, audit_seq CASCADE;
```

---

## Key Constraints and Limits

### Identifier Limits
| Constraint | Limit |
|------------|-------|
| View / MV / sequence name | 63 bytes (`NAMEDATALEN-1`, default `NAMEDATALEN=64`) |
| View / MV column name | 63 bytes |
| Sequence arithmetic range | 8-byte integer (`-9223372036854775808` .. `9223372036854775807`); sequences are bigint-based even when typed `smallint`/`integer` |

### View vs. Materialized View
| Property | View | Materialized View |
|----------|------|-------------------|
| Storage | Not materialized (query runs on reference) | Physically stored as a table |
| Refresh | N/A — always current | Manual `REFRESH MATERIALIZED VIEW` |
| `TEMPORARY`/`UNLOGGED` | Supported | Not supported |
| Indexes | N/A | Supported (like a table) |
| `CONCURRENTLY` refresh | N/A | Requires a non-partial, non-expression `UNIQUE` index and prior population |
| Updatable | Auto-updatable under conditions; `INSTEAD OF` triggers / rules otherwise | Read-only (refresh replaces all rows) |

### CHECK OPTION Cascade Behavior
| Scope | Checks |
|-------|--------|
| `LOCAL` | Only this view's conditions |
| `CASCADED` (default) | This view's conditions plus all underlying base views' conditions |
| Trigger/rule-updatable base view | Check does NOT cascade; check options defined directly on such a view are ignored |

### Sequence Defaults by Direction
| Direction | Default MINVALUE | Default MAXVALUE | Default START |
|-----------|------------------|------------------|--------------|
| Ascending (`INCREMENT > 0`) | 1 | max of data type | MINVALUE |
| Descending (`INCREMENT < 0`) | min of data type | -1 | MAXVALUE |

---

## See Also

- `table-definition.md` — `CREATE TABLE`, `GENERATED ... AS IDENTITY`, `serial` types, storage parameters, access methods
- `index-definition.md` — `CREATE INDEX`, including the `UNIQUE` index required for `REFRESH MATERIALIZED VIEW CONCURRENTLY`
- `data-modification.md` — `INSERT`/`UPDATE`/`MERGE` on updatable views
- `select-syntax.md` — the query grammar usable in `AS query`
- `testing/domains/partitioning.md` — MV/sequence behavior on partitioned base relations, identity-column sequence backing
