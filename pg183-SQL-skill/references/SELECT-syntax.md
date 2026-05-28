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