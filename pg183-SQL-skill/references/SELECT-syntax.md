# SELECT Syntax Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-select.html

## Synopsis

```sql
[ WITH [ RECURSIVE ] with_query [, ...] ]
SELECT [ ALL | DISTINCT [ ON ( expression [, ...] ) ] ]
    [ { * | expression [ [ AS ] output_name ] } [, ...] ]
    [ FROM from_item [, ...] ]
    [ WHERE condition ]
    [ GROUP BY [ ALL | DISTINCT ] grouping_element [, ...] ]
    [ HAVING condition ]
    [ WINDOW window_name AS ( window_definition ) [, ...] ]
    [ { UNION | INTERSECT | EXCEPT } [ ALL | DISTINCT ] select ]
    [ ORDER BY expression [ ASC | DESC | USING operator ] [ NULLS { FIRST | LAST } ] [, ...] ]
    [ LIMIT { count | ALL } ]
    [ OFFSET start [ ROW | ROWS ] ]
    [ FETCH { FIRST | NEXT } [ count ] { ROW | ROWS } { ONLY | WITH TIES } ]
    [ FOR { UPDATE | NO KEY UPDATE | SHARE | KEY SHARE } [ OF from_reference [, ...] ] [ NOWAIT | SKIP LOCKED ] [...] ]
```

## FROM Item Types

```sql
-- Table reference
[ ONLY ] table_name [ * ] [ [ AS ] alias [ ( column_alias [, ...] ) ] ]
    [ TABLESAMPLE sampling_method ( argument [, ...] ) [ REPEATABLE ( seed ) ] ]

-- Subquery
[ LATERAL ] ( select ) [ [ AS ] alias [ ( column_alias [, ...] ) ] ]

-- WITH query reference
with_query_name [ [ AS ] alias [ ( column_alias [, ...] ) ] ]

-- Function call
[ LATERAL ] function_name ( [ argument [, ...] ] )
    [ WITH ORDINALITY ] [ [ AS ] alias [ ( column_alias [, ...] ) ] ]
[ LATERAL ] function_name ( [ argument [, ...] ] ) [ AS ] alias ( column_definition [, ...] )
[ LATERAL ] function_name ( [ argument [, ...] ] ) AS ( column_definition [, ...] )
[ LATERAL ] ROWS FROM( function_name ( [ argument [, ...] ] ) [ AS ( column_definition [, ...] ) ] [, ...] )
    [ WITH ORDINALITY ] [ [ AS ] alias [ ( column_alias [, ...] ) ] ]

-- Join
from_item join_type from_item { ON join_condition | USING ( join_column [, ...] ) [ AS join_using_alias ] }
from_item NATURAL join_type from_item
from_item CROSS JOIN from_item
```

## Join Types

| Join Type | Description |
|-----------|-------------|
| `[ INNER ] JOIN` | Returns matching rows from both tables |
| `LEFT [ OUTER ] JOIN` | Returns all left rows + matching right rows (NULL for unmatched) |
| `RIGHT [ OUTER ] JOIN` | Returns all right rows + matching left rows (NULL for unmatched) |
| `FULL [ OUTER ] JOIN` | Returns all rows from both tables (NULL for unmatched) |
| `CROSS JOIN` | Cartesian product (equivalent to INNER JOIN ON TRUE) |
| `NATURAL JOIN` | USING all columns with matching names |

## GROUP BY Elements

```sql
()
expression
( expression [, ...] )
ROLLUP ( { expression | ( expression [, ...] ) } [, ...] )
CUBE ( { expression | ( expression [, ...] ) } [, ...] )
GROUPING SETS ( grouping_element [, ...] )
```

## WITH Query Definition

```sql
with_query_name [ ( column_name [, ...] ) ] AS [ [ NOT ] MATERIALIZED ] ( select | values | insert | update | delete | merge )
    [ SEARCH { BREADTH | DEPTH } FIRST BY column_name [, ...] SET search_seq_col_name ]
    [ CYCLE column_name [, ...] SET cycle_mark_col_name [ TO cycle_mark_value DEFAULT cycle_mark_default ] USING cycle_path_col_name ]
```

## Window Definition

```sql
[ existing_window_name ]
[ PARTITION BY expression [, ...] ]
[ ORDER BY expression [ ASC | DESC | USING operator ] [ NULLS { FIRST | LAST } ] [, ...] ]
[ frame_clause ]

-- Frame clause
{ RANGE | ROWS | GROUPS } frame_start [ frame_exclusion ]
{ RANGE | ROWS | GROUPS } BETWEEN frame_start AND frame_end [ frame_exclusion ]

-- Frame boundaries
UNBOUNDED PRECEDING
offset PRECEDING
CURRENT ROW
offset FOLLOWING
UNBOUNDED FOLLOWING

-- Frame exclusion
EXCLUDE CURRENT ROW
EXCLUDE GROUP
EXCLUDE TIES
EXCLUDE NO OTHERS
```

## Key Constraints and Limits

### Identifier Constraints
| Constraint | Limit |
|------------|-------|
| Identifier length | 63 bytes max (NAMEDATALEN - 1) |
| Column aliases | Same as identifier limits |
| WITH query names | Same as identifier limits |

### Numeric Limits in SELECT
| Expression | Limit |
|------------|-------|
| LIMIT count | Must be non-negative integer |
| OFFSET start | Must be non-negative integer |
| FETCH count | Must be non-negative integer |
| TABLESAMPLE percentage | 0 to 100 |

### Semantic Constraints

1. **DISTINCT ON**: Expressions must match leftmost ORDER BY expressions
2. **GROUP BY**: Ungrouped columns can only appear in aggregate functions or must be functionally dependent on grouped columns
3. **HAVING**: Must reference grouping columns or aggregate functions
4. **FOR UPDATE/SHARE**: Cannot use with GROUP BY, HAVING, DISTINCT, or WINDOW
5. **LATERAL**: RIGHT JOIN LATERAL cannot reference left table columns
6. **RECURSIVE WITH**: Self-reference must be on right side of UNION
7. **Frame boundaries**: frame_start cannot be UNBOUNDED FOLLOWING; frame_end cannot be UNBOUNDED PRECEDING

### Order of Evaluation

1. WITH queries computed first
2. FROM elements computed (cross-join if multiple)
3. WHERE filters rows
4. GROUP BY aggregates
5. HAVING filters groups
6. SELECT output expressions computed
7. DISTINCT removes duplicates
8. UNION/INTERSECT/EXCEPT combines
9. ORDER BY sorts
10. LIMIT/OFFSET/FETCH restricts
11. FOR UPDATE/SHARE locks

## Common Syntax Patterns

### Basic SELECT
```sql
SELECT * FROM table_name;
SELECT col1, col2 FROM table_name WHERE condition;
```

### SELECT with JOIN
```sql
SELECT a.col1, b.col2
FROM table_a a
INNER JOIN table_b b ON a.id = b.a_id;
```

### SELECT with GROUP BY
```sql
SELECT category, COUNT(*) AS count
FROM products
GROUP BY category
HAVING COUNT(*) > 5;
```

### SELECT with Window Functions
```sql
SELECT name, salary,
       ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rank
FROM employees;
```

### SELECT with WITH (CTE)
```sql
WITH regional_sales AS (
    SELECT region, SUM(amount) AS total_sales
    FROM orders
    GROUP BY region
)
SELECT region, total_sales
FROM regional_sales
WHERE total_sales > 100000;
```

### Recursive WITH
```sql
WITH RECURSIVE hierarchy AS (
    SELECT id, parent_id, name, 1 AS level
    FROM employees WHERE parent_id IS NULL
    UNION ALL
    SELECT e.id, e.parent_id, e.name, h.level + 1
    FROM employees e
    JOIN hierarchy h ON e.parent_id = h.id
)
SELECT * FROM hierarchy ORDER BY level;
```

## Forbidden Combinations

| Combination | Reason |
|-------------|--------|
| DISTINCT + FOR UPDATE | Locking requires unique row identification |
| GROUP BY + FOR UPDATE | Grouping produces virtual rows |
| HAVING + FOR UPDATE | HAVING works on groups |
| WINDOW + FOR UPDATE | Window functions work on result set |

## Notes

- `TABLE` command is shorthand for `SELECT * FROM table_name`
- `*` expands to all columns from all tables in FROM
- `table_name.*` expands to all columns from that specific table
- ORDER BY can reference output column names or ordinal positions (1, 2, 3...)
- NULLS FIRST/LAST controls NULL ordering (default depends on ASC/DESC)
- LIMIT ALL is equivalent to omitting LIMIT
- FOR UPDATE requires UPDATE privilege on at least one column

## See Also

- INSERT, UPDATE, DELETE, MERGE
- VALUES, TABLE
- WITH Clause documentation (Section 7.8)
- Window Functions (Section 3.5, 4.2.8, 7.2.5)

---

## SELECT INTO

**Purpose**: Define a new table and fill it with data computed by a query — the data is not returned to the client (a `CREATE TABLE AS` variant).

### Synopsis

```sql
[ WITH [ RECURSIVE ] with_query [, ...] ]
SELECT [ ALL | DISTINCT [ ON ( expression [, ...] ) ] ]
    [ { * | expression [ [ AS ] output_name ] } [, ...] ]
    INTO [ TEMPORARY | TEMP | UNLOGGED ] [ TABLE ] new_table
    [ FROM from_item [, ...] ]
    [ WHERE condition ]
    [ GROUP BY expression [, ...] ]
    [ HAVING condition ]
    [ WINDOW window_name AS ( window_definition ) [, ...] ]
    [ { UNION | INTERSECT | EXCEPT } [ ALL | DISTINCT ] select ]
    [ ORDER BY expression [ ASC | DESC | USING operator ] [ NULLS { FIRST | LAST } ] [, ...] ]
    [ LIMIT { count | ALL } ]
    [ OFFSET start [ ROW | ROWS ] ]
    [ FETCH { FIRST | NEXT } [ count ] { ROW | ROWS } ONLY ]
    [ FOR { UPDATE | SHARE } [ OF table_name [, ...] ] [ NOWAIT ] [...] ]
```

### Key Parameters

| Parameter | Description |
|-----------|-------------|
| `TEMPORARY` / `TEMP` | If specified, the table is created as a temporary table (see CREATE TABLE) |
| `UNLOGGED` | If specified, the table is created as an unlogged table (see CREATE TABLE) |
| `TABLE` | Optional keyword after `INTO` modifiers; noise word for readability |
| `new_table` | The name (optionally schema-qualified) of the table to be created |
| All other clauses | Identical to SELECT (FROM, WHERE, GROUP BY, HAVING, WINDOW, UNION/INTERSECT/EXCEPT, ORDER BY, LIMIT, OFFSET, FETCH, FOR UPDATE/SHARE) |

### Key Constraints

1. **Variant of CREATE TABLE AS**: `SELECT INTO` is functionally similar to `CREATE TABLE AS`; the latter is the recommended syntax.
2. **Not for application code**: `SELECT INTO` is not available in ECPG or PL/pgSQL, because they interpret the `INTO` clause differently (selecting into scalar variables). Use `CREATE TABLE AS` in new code.
3. **Superset in CREATE TABLE AS**: `CREATE TABLE AS` offers a superset of functionality — `SELECT INTO` does not allow specifying the table's access method (`USING method`) or tablespace (`TABLESPACE tablespace_name`). The default table access method is always chosen for the new table.
4. **Column names/types**: The new table's columns take the names and data types associated with the output columns of the SELECT.
5. **No data returned**: Unlike a normal SELECT, the computed data is written to `new_table` and not returned to the client.
6. **SQL standard divergence**: The SQL standard uses `SELECT INTO` to select values into scalar variables of a host program; PostgreSQL's table-creation usage is historical.

### Examples

```sql
-- Create a new table films_recent consisting of only recent entries from films
SELECT * INTO films_recent FROM films WHERE date_prod >= '2002-01-01';

-- Temporary table variant
SELECT * INTO TEMP TABLE recent_films FROM films WHERE date_prod >= '2002-01-01';

-- Unlogged table variant
SELECT * INTO UNLOGGED TABLE recent_films_ul FROM films WHERE date_prod >= '2002-01-01';
```

### See Also

- CREATE TABLE AS (preferred)
- [`SELECT`](#select-syntax-reference-postgresql-183)

---

## VALUES

**Purpose**: Compute a row value or set of row values specified by value expressions; most commonly used to generate a "constant table" within a larger command, but can be used on its own.

### Synopsis

```sql
VALUES ( expression [, ...] ) [, ...]
    [ ORDER BY sort_expression [ ASC | DESC | USING operator ] [, ...] ]
    [ LIMIT { count | ALL } ]
    [ OFFSET start [ ROW | ROWS ] ]
    [ FETCH { FIRST | NEXT } [ count ] { ROW | ROWS } ONLY ]
```

### Key Parameters

| Parameter | Description |
|-----------|-------------|
| `expression` | A constant or expression to compute and insert at the indicated place in the resulting table. At the top level of an INSERT, `DEFAULT` indicates the destination column's default value (not valid in other contexts) |
| `sort_expression` | An expression or integer constant indicating how to sort the result rows; may refer to columns as `column1`, `column2`, etc. (see ORDER BY in SELECT) |
| `operator` | A sorting operator (see ORDER BY in SELECT) |
| `count` | Maximum number of rows to return (see LIMIT in SELECT) |
| `start` | Number of rows to skip before returning rows (see LIMIT in SELECT) |

### Key Constraints

1. **Equal row width**: When more than one row is specified, all rows must have the same number of elements.
2. **Column type determination**: The data types of the resulting table's columns are determined by combining the explicit or inferred types of the expressions in that column, using the same rules as for `UNION` (Section 10.5).
3. **Syntactic equivalence to SELECT**: VALUES is syntactically allowed anywhere that SELECT is; the grammar treats it like a SELECT, so `ORDER BY`, `LIMIT`/`FETCH FIRST`, and `OFFSET` are all permitted.
4. **Use sites**: Can serve as (a) a standalone command returning a result set, (b) the value source for an `INSERT`, (c) a CTE body in a `WITH` query, or (d) a derived table in a `FROM` clause (an `AS` alias is required when used in FROM, just as for SELECT).
5. **DEFAULT only in INSERT**: `DEFAULT` is only valid inside a VALUES list that is the top-level value source of an INSERT.
6. **Large lists**: Avoid very large numbers of rows in a standalone VALUES (out-of-memory / poor performance). VALUES within INSERT is a special case — the target column types are known from the INSERT target table, so larger lists are practical.
7. **Default column names**: Columns are named `column1`, `column2`, etc. by default; supplying names via `AS` is good practice.
8. **Type coercion**: In INSERT, values are auto-coerced to the destination column type. In other contexts, coercing the first entry of a column may be necessary to fix the assumed type for all entries.
9. **Portability**: `LIMIT` and `OFFSET` on VALUES are PostgreSQL extensions.

### Examples

```sql
-- A bare VALUES command returning a two-column, three-row table
VALUES (1, 'one'), (2, 'two'), (3, 'three');

-- Equivalent UNION ALL form
SELECT 1 AS column1, 'one' AS column2
UNION ALL
SELECT 2, 'two'
UNION ALL
SELECT 3, 'three';

-- Most common use: value source for INSERT
INSERT INTO films (code, title, did, date_prod, kind)
VALUES ('T_601', 'Yojimbo', 106, '1961-06-16', 'Drama');

-- DEFAULT entries in an INSERT VALUES list
INSERT INTO films VALUES
    ('UA502', 'Bananas', 105, DEFAULT, 'Comedy', '82 minutes'),
    ('T_601', 'Yojimbo', 106, DEFAULT, 'Drama', DEFAULT);

-- VALUES as a derived table in a FROM clause (AS alias required)
SELECT f.*
FROM films f, (VALUES('MGM', 'Horror'), ('UA', 'Sci-Fi')) AS t (studio, kind)
WHERE f.studio = t.studio AND f.kind = t.kind;

-- VALUES in a FROM clause feeding an UPDATE
UPDATE employees SET salary = salary * v.increase
FROM (VALUES(1, 200000, 1.2), (2, 400000, 1.4)) AS v (depno, target, increase)
WHERE employees.depno = v.depno AND employees.sales >= v.target;

-- Fixing the column type by coercing the first entry
SELECT * FROM machines
WHERE ip_address IN (VALUES('192.168.0.1'::inet), ('192.168.0.10'), ('192.168.1.43'));

-- VALUES inside a WITH (CTE)
WITH consts(x, y) AS (VALUES (1, 2), (3, 4))
SELECT * FROM consts;

-- LIMIT / ORDER BY / OFFSET on a standalone VALUES
VALUES (1, 'one'), (2, 'two'), (3, 'three')
ORDER BY column1 DESC
LIMIT 2;
```

### See Also

- INSERT, SELECT
- [`SELECT`](#select-syntax-reference-postgresql-183)

---

## EXPLAIN

**Purpose**: Display the execution plan that the PostgreSQL planner generates for a supplied statement — without executing it (unless `ANALYZE` is given).

### Synopsis

```sql
EXPLAIN [ ( option [, ...] ) ] statement

where option can be one of:

    ANALYZE [ boolean ]
    VERBOSE [ boolean ]
    COSTS [ boolean ]
    SETTINGS [ boolean ]
    GENERIC_PLAN [ boolean ]
    BUFFERS [ boolean ]
    SERIALIZE [ { NONE | TEXT | BINARY } ]
    WAL [ boolean ]
    TIMING [ boolean ]
    SUMMARY [ boolean ]
    MEMORY [ boolean ]
    FORMAT { TEXT | XML | JSON | YAML }
```

### Key Parameters

| Parameter | Description |
|-----------|-------------|
| `ANALYZE` | Carry out the command and show actual run times and other statistics. Defaults to `FALSE`. **Executes the statement — side effects occur.** |
| `VERBOSE` | Display additional plan info (output column lists per node, schema-qualified names, range table aliases, trigger names, query identifier). Defaults to `FALSE`. |
| `COSTS` | Include estimated startup/total cost, row count, and row width per node. Defaults to `TRUE`. |
| `SETTINGS` | Include configuration parameters affecting query planning whose value differs from the built-in default. Defaults to `FALSE`. |
| `GENERIC_PLAN` | Allow `$1` placeholders and generate a generic plan independent of parameter values. Cannot be used with `ANALYZE`. Defaults to `FALSE`. |
| `BUFFERS` | Include buffer usage (shared/local/temp blocks hit, read, dirtied, written; I/O time if `track_io_timing` enabled). Automatically included when `ANALYZE` is used. |
| `SERIALIZE` | Include the cost of serializing output (text/binary conversion for the client). `NONE` (default) performs no conversion; `TEXT`/`BINARY` perform and measure it. Requires `ANALYZE`. Bare `SERIALIZE` means `TEXT`. |
| `WAL` | Include WAL record generation (record count, full page images, bytes, WAL-buffer-full count). Requires `ANALYZE`. Defaults to `FALSE`. |
| `TIMING` | Include actual startup time and per-node time. Requires `ANALYZE`. Defaults to `TRUE`; disabling reduces clock-read overhead. |
| `SUMMARY` | Include summary information (e.g., totaled timing) after the plan. Included by default with `ANALYZE`; otherwise off by default. |
| `MEMORY` | Include precise planner memory consumption (in-memory structures + allocation overhead). Defaults to `FALSE`. |
| `FORMAT` | Output format: `TEXT` (default), `XML`, `JSON`, or `YAML`. Non-text contains the same info, easier for programs to parse. |
| `boolean` | `TRUE`/`ON`/`1` enables; `FALSE`/`OFF`/`0` disables; omitted means `TRUE`. |
| `statement` | Any `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `VALUES`, `EXECUTE`, `DECLARE`, `CREATE TABLE AS`, or `CREATE MATERIALIZED VIEW AS` statement. |

### Key Constraints

1. **No execution by default**: Plain `EXPLAIN` displays the planner's estimated plan and costs only; the statement is not executed, so it produces no side effects.
2. **ANALYZE executes the statement**: With `ANALYZE`, the statement is actually run. Although EXPLAIN discards any output a SELECT would return, **other side effects of the statement happen as usual** (INSERT/UPDATE/DELETE/MERGE modify data). To inspect a DML plan without affecting data, wrap it in a transaction that is rolled back:
   ```sql
   BEGIN;
   EXPLAIN ANALYZE ...;
   ROLLBACK;
   ```
3. **Option dependencies**: `BUFFERS`, `SERIALIZE`, `WAL`, and `TIMING` all require `ANALYZE` to be enabled. `GENERIC_PLAN` cannot be combined with `ANALYZE`.
4. **Network cost not measurable**: EXPLAIN never sends resulting data to the client, so network transmission costs cannot be investigated via `SERIALIZE`.
5. **Statistics dependency**: Plan quality depends on `pg_statistic` being up-to-date. The autovacuum daemon maintains this automatically, but a manual `ANALYZE` may be needed after large data changes.
6. **ANALYZE profiling overhead**: `EXPLAIN ANALYZE` adds profiling overhead; it can take significantly longer than normal execution, especially for plan nodes with very short per-execution time on platforms with slow clock syscalls.
7. **Plan stability**: Numbers and even the selected strategy may vary across PostgreSQL releases due to planner improvements; cost estimates can also change after a fresh `ANALYZE` (random sampling).
8. **Testing cross-links**: For interpreting plan output and planner statistics, see [`../testing/domains/planner-stats.md`](../testing/domains/planner-stats.md). For parallel-query worker counts shown in plans (e.g., `Workers Planned`), see [`../testing/domains/parallel-query.md`](../testing/domains/parallel-query.md).

### Examples

```sql
-- Plain plan for a simple query
EXPLAIN SELECT * FROM foo;

-- JSON output format
EXPLAIN (FORMAT JSON) SELECT * FROM foo;

-- Index scan plan
EXPLAIN SELECT * FROM foo WHERE i = 4;

-- Suppress cost estimates
EXPLAIN (COSTS FALSE) SELECT * FROM foo WHERE i = 4;

-- Aggregate plan
EXPLAIN SELECT sum(i) FROM foo WHERE i < 10;

-- EXPLAIN ANALYZE on a prepared query (executes it; profile overhead applies)
PREPARE query(int, int) AS SELECT sum(bar) FROM test
    WHERE id > $1 AND id < $2
    GROUP BY foo;
EXPLAIN ANALYZE EXECUTE query(100, 200);

-- Generic plan for a parameterized query (no ANALYZE)
EXPLAIN (GENERIC_PLAN)
    SELECT sum(bar) FROM test
    WHERE id > $1 AND id < $2
    GROUP BY foo;

-- Inspect a DML plan without side effects
BEGIN;
EXPLAIN ANALYZE UPDATE accounts SET balance = balance * 1.01;
ROLLBACK;

-- BUFFERS + WAL + VERBOSE together
EXPLAIN (ANALYZE, BUFFERS, WAL, VERBOSE) SELECT * FROM tenk1 WHERE unique1 < 100;
```

### See Also

- PREPARE, EXECUTE, DEALLOCATE
- ANALYZE (the SQL command, for statistics)
- [`SELECT`](#select-syntax-reference-postgresql-183)
- [`../testing/domains/planner-stats.md`](../testing/domains/planner-stats.md) — plan output and planner statistics
- [`../testing/domains/parallel-query.md`](../testing/domains/parallel-query.md) — parallel worker counts in plans
