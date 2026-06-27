# Data Modification Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-insert.html

---

## INSERT

**Purpose**: Create new rows in a table

### Synopsis
```sql
[ WITH [ RECURSIVE ] with_query [, ...] ]
INSERT INTO table_name [ AS alias ] [ ( column_name [, ...] ) ]
    [ OVERRIDING { SYSTEM | USER } VALUE ]
    { DEFAULT VALUES | VALUES ( { expression | DEFAULT } [, ...] ) [, ...] | query }
    [ ON CONFLICT [ conflict_target ] conflict_action ]
    [ RETURNING [ WITH ( { OLD | NEW } AS output_alias [, ...] ) ]
        { * | output_expression [ [ AS ] output_name ] } [, ...] ]
```

### conflict_target
```sql
( { index_column_name | ( index_expression ) } [ COLLATE collation ] [ opclass ] [, ...] )
    [ WHERE index_predicate ]
ON CONSTRAINT constraint_name
```

### conflict_action
```sql
DO NOTHING
DO UPDATE SET { column_name = { expression | DEFAULT } |
    ( column_name [, ...] ) = [ ROW ] ( { expression | DEFAULT } [, ...] ) |
    ( column_name [, ...] ) = ( sub-SELECT ) } [, ...]
    [ WHERE condition ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `table_name` | Target table name (optionally schema-qualified) |
| `alias` | Substitute name for target table |
| `column_name` | Column name in target table |
| `OVERRIDING SYSTEM VALUE` | Override identity columns with explicit values |
| `OVERRIDING USER VALUE` | Ignore explicit values for identity columns |
| `DEFAULT VALUES` | Fill all columns with default values |
| `expression` | Value expression to assign |
| `DEFAULT` | Use column's default value |
| `query` | SELECT query supplying rows to insert |

### ON CONFLICT Clause
| Action | Description |
|--------|-------------|
| `DO NOTHING` | Skip row if conflict detected |
| `DO UPDATE` | Update existing row instead of inserting |

### Constraints
- Column count must match values count (or use column list)
- ON CONFLICT requires unique index or constraint
- `excluded` table references proposed insertion values
- NOT DEFERRABLE constraints only supported as arbiters
- Partitioned tables: row routed to appropriate partition
- Cannot update partition key in ON CONFLICT DO UPDATE

---

## UPDATE

**Purpose**: Update rows of a table

### Synopsis
```sql
[ WITH [ RECURSIVE ] with_query [, ...] ]
UPDATE [ ONLY ] table_name [ * ] [ [ AS ] alias ]
    SET { column_name = { expression | DEFAULT } |
        ( column_name [, ...] ) = [ ROW ] ( { expression | DEFAULT } [, ...] ) |
        ( column_name [, ...] ) = ( sub-SELECT ) } [, ...]
    [ FROM from_item [, ...] ]
    [ WHERE condition | WHERE CURRENT OF cursor_name ]
    [ RETURNING [ WITH ( { OLD | NEW } AS output_alias [, ...] ) ]
        { * | output_expression [ [ AS ] output_name ] } [, ...] ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `table_name` | Target table name |
| `alias` | Substitute name for target table |
| `column_name` | Column to update |
| `expression` | New value expression |
| `DEFAULT` | Set to default value |
| `sub-SELECT` | Subquery providing values (max 1 row) |
| `from_item` | Table for join-style update |
| `condition` | WHERE condition |
| `cursor_name` | Cursor for WHERE CURRENT OF |
| `RETURNING` | Return updated rows |

### Constraints
- Omitting WHERE updates ALL rows
- FROM join: ensure at most 1 match per target row
- Cannot include table name in SET clause (e.g., `table.col = 1` is invalid)
- Partition key update may move row to different partition
- Row movement is DELETE + INSERT internally
- WHERE CURRENT OF requires non-grouping cursor

### RETURNING OLD/NEW
- `OLD.column_name` - Pre-update value
- `NEW.column_name` - Post-update value
- Unqualified column returns NEW value by default

---

## DELETE

**Purpose**: Delete rows of a table

### Synopsis
```sql
[ WITH [ RECURSIVE ] with_query [, ...] ]
DELETE FROM [ ONLY ] table_name [ * ] [ [ AS ] alias ]
    [ USING from_item [, ...] ]
    [ WHERE condition | WHERE CURRENT OF cursor_name ]
    [ RETURNING [ WITH ( { OLD | NEW } AS output_alias [, ...] ) ]
        { * | output_expression [ [ AS ] output_name ] } [, ...] ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `table_name` | Target table name |
| `alias` | Substitute name for target table |
| `from_item` | Table for USING clause (join-style) |
| `condition` | WHERE condition |
| `cursor_name` | Cursor for WHERE CURRENT OF |
| `RETURNING` | Return deleted rows |

### Constraints
- Omitting WHERE deletes ALL rows (use TRUNCATE for faster operation)
- USING clause allows referencing other tables
- WHERE CURRENT OF requires non-grouping cursor
- RETURNING returns OLD values (NEW values are NULL for simple DELETE)
- ON DELETE rules may cause INSERT/UPDATE, making NEW non-NULL

---

## MERGE

**Purpose**: Conditionally insert, update, or delete rows (UPSERT)

### Synopsis
```sql
[ WITH with_query [, ...] ]
MERGE INTO [ ONLY ] target_table_name [ * ] [ [ AS ] target_alias ]
    USING data_source ON join_condition
    when_clause [...]
    [ RETURNING [ WITH ( { OLD | NEW } AS output_alias [, ...] ) ]
        { * | output_expression [ [ AS ] output_name ] } [, ...] ]
```

### data_source
```sql
{ [ ONLY ] source_table_name [ * ] | ( source_query ) } [ [ AS ] source_alias ]
```

### when_clause
```sql
{ WHEN MATCHED [ AND condition ] THEN { merge_update | merge_delete | DO NOTHING } |
  WHEN NOT MATCHED BY SOURCE [ AND condition ] THEN { merge_update | merge_delete | DO NOTHING } |
  WHEN NOT MATCHED [ BY TARGET ] [ AND condition ] THEN { merge_insert | DO NOTHING } }
```

### merge_insert
```sql
INSERT [( column_name [, ...] )] [ OVERRIDING { SYSTEM | USER } VALUE ]
    { VALUES ( { expression | DEFAULT } [, ...] ) | DEFAULT VALUES }
```

### merge_update
```sql
UPDATE SET { column_name = { expression | DEFAULT } |
    ( column_name [, ...] ) = [ ROW ] ( { expression | DEFAULT } [, ...] ) |
    ( column_name [, ...] ) = ( sub-SELECT ) } [, ...]
```

### merge_delete
```sql
DELETE
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `target_table_name` | Table to merge into |
| `target_alias` | Alias for target table |
| `source_table_name` | Source table name |
| `source_query` | Source query (SELECT or VALUES) |
| `join_condition` | Join condition for matching |
| `when_clause` | Conditional action clauses |
| `merge_action()` | Function returning action type in RETURNING |

### WHEN Clause Types
| Clause | Meaning |
|--------|---------|
| `WHEN MATCHED` | Source row matches target row |
| `WHEN NOT MATCHED BY SOURCE` | Target row has no matching source |
| `WHEN NOT MATCHED [BY TARGET]` | Source row has no matching target |

### Constraints
- At least one WHEN clause required
- WHEN clauses evaluated in order specified
- Only ONE action executed per candidate row
- `WHEN MATCHED` condition can reference both source and target
- `WHEN NOT MATCHED BY SOURCE` condition only target columns
- `WHEN NOT MATCHED BY TARGET` condition only source columns
- Cannot update partition key to move row
- Target row should join to at most one source row
- WITH RECURSIVE not supported
- Not supported on materialized views, foreign tables, or tables with rules

---

## COPY

**Purpose**: Copy data between file and table

### Synopsis
```sql
-- From file to table
COPY table_name [ ( column_name [, ...] ) ] FROM { 'filename' | PROGRAM 'command' | STDIN }
    [ [ WITH ] ( option [, ...] ) ]
    [ WHERE condition ]

-- From table to file
COPY { table_name [ ( column_name [, ...] ) ] | ( query ) } TO { 'filename' | PROGRAM 'command' | STDOUT }
    [ [ WITH ] ( option [, ...] ) ]
```

### Options
| Option | Description |
|--------|-------------|
| `FORMAT format_name` | text, csv, or binary (default: text) |
| `FREEZE [ boolean ]` | Copy with rows already frozen |
| `DELIMITER 'delimiter_character'` | Column separator (tab or comma) |
| `NULL 'null_string'` | Null value representation (\N or empty) |
| `DEFAULT 'default_string'` | Default value representation (FROM only) |
| `HEADER [ boolean | MATCH ]` | Header line with column names |
| `QUOTE 'quote_character'` | Quoting character (CSV only) |
| `ESCAPE 'escape_character'` | Escape character (CSV only) |
| `FORCE_QUOTE { ( column ) | * }` | Force quote all values (TO only) |
| `FORCE_NOT_NULL ( column [, ...] )` | Do not match null string (FROM only) |
| `FORCE_NULL ( column [, ...] )` | Match null string (FROM only) |
| `ON_ERROR error_action` | stop, ignore (FROM only) |
| `REJECT_LIMIT maxerror` | Max errors before stopping |
| `ENCODING 'encoding_name'` | File encoding |
| `LOG_VERBOSITY verbosity` | Log verbosity level |

### Constraints
- File must be accessible by PostgreSQL user (server viewpoint)
- PROGRAM executes command on server
- STDIN/STDOUT transmitted via client connection
- FREEZE only allowed when table created/truncated in current subtransaction
- Input file must have matching column count (or use column list)
- WHERE clause filters incoming data (FROM only)
- Query must be parenthesized for COPY TO

---

## TRUNCATE

**Purpose**: Empty a table (faster than DELETE)

### Synopsis
```sql
TRUNCATE [ TABLE ] [ ONLY ] name [ * ] [, ... ]
    [ RESTART IDENTITY | CONTINUE IDENTITY ]
    [ CASCADE | RESTRICT ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Table name to truncate |
| `ONLY` | Truncate only named table (not descendants) |
| `*` | Explicitly include descendants |
| `RESTART IDENTITY` | Restart owned sequences |
| `CONTINUE IDENTITY` | Do not change sequences (default) |
| `CASCADE` | Truncate dependent tables |
| `RESTRICT` | Refuse if dependent tables exist (default) |

### Constraints
- Requires TRUNCATE privilege
- Acquires ACCESS EXCLUSIVE lock
- Cannot truncate table with FK references unless CASCADE or all included
- Does NOT fire ON DELETE triggers (fires ON TRUNCATE triggers)
- Not MVCC-safe (appears empty to pre-truncation snapshots)
- Transaction-safe (rolls back if transaction aborts)
- Cannot truncate foreign tables unless FDW supports it
- Partition: siblings untouched but cascading affects all referencing

### Differences from DELETE
| Feature | TRUNCATE | DELETE |
|---------|----------|--------|
| Speed | Faster | Slower |
| Scan | No table scan | Scans table |
| Space reclaim | Immediate | Needs VACUUM |
| Triggers | ON TRUNCATE only | ON DELETE |
| MVCC-safe | No | Yes |
| WHERE clause | No | Yes |
| RETURNING | No | Yes |

---

## Examples

### INSERT Examples
```sql
-- Basic insert
INSERT INTO films VALUES ('UA502', 'Bananas', 105, '1971-07-13', 'Comedy');

-- Insert with column list
INSERT INTO films (code, title) VALUES ('T_601', 'Yojimbo');

-- Insert with DEFAULT
INSERT INTO films VALUES ('UA502', DEFAULT, DEFAULT, 'Comedy');

-- Insert from query
INSERT INTO films SELECT * FROM tmp_films WHERE date_prod < '2004-05-07';

-- Insert with RETURNING
INSERT INTO distributors (did, dname) VALUES (DEFAULT, 'XYZ Widgets') RETURNING did;

-- Upsert (ON CONFLICT)
INSERT INTO distributors (did, dname) VALUES (5, 'Gizmo')
ON CONFLICT (did) DO UPDATE SET dname = EXCLUDED.dname;

-- ON CONFLICT DO NOTHING
INSERT INTO distributors (did, dname) VALUES (7, 'Redline')
ON CONFLICT (did) DO NOTHING;
```

### UPDATE Examples
```sql
-- Basic update
UPDATE films SET kind = 'Dramatic' WHERE kind = 'Drama';

-- Update with DEFAULT
UPDATE weather SET temp_lo = temp_lo+1, prcp = DEFAULT
WHERE city = 'San Francisco';

-- Update with FROM
UPDATE employees SET sales_count = sales_count + 1
FROM accounts WHERE accounts.name = 'Acme' AND employees.id = accounts.sales_person;

-- Update with RETURNING
UPDATE weather SET temp_lo = temp_lo+1
WHERE city = 'San Francisco' RETURNING temp_lo, old.prcp AS old_prcp;

-- WHERE CURRENT OF
UPDATE films SET kind = 'Dramatic' WHERE CURRENT OF c_films;
```

### DELETE Examples
```sql
-- Basic delete
DELETE FROM films WHERE kind <> 'Musical';

-- Delete all (use TRUNCATE instead for speed)
DELETE FROM films;

-- Delete with USING
DELETE FROM films USING producers
WHERE producer_id = producers.id AND producers.name = 'foo';

-- Delete with RETURNING
DELETE FROM tasks WHERE status = 'DONE' RETURNING *;

-- WHERE CURRENT OF
DELETE FROM tasks WHERE CURRENT OF c_tasks;
```

### MERGE Examples
```sql
-- Basic merge
MERGE INTO customer_account ca
USING recent_transactions t ON t.customer_id = ca.customer_id
WHEN MATCHED THEN UPDATE SET balance = balance + transaction_value
WHEN NOT MATCHED THEN INSERT (customer_id, balance)
    VALUES (t.customer_id, t.transaction_value);

-- Complex merge with all actions
MERGE INTO wines w USING wine_stock_changes s ON s.winename = w.winename
WHEN NOT MATCHED AND s.stock_delta > 0 THEN
    INSERT VALUES(s.winename, s.stock_delta)
WHEN MATCHED AND w.stock + s.stock_delta > 0 THEN
    UPDATE SET stock = w.stock + s.stock_delta
WHEN MATCHED THEN DELETE
RETURNING merge_action(), w.winename;

-- Full merge (insert, update, delete)
MERGE INTO wines w USING new_wine_list s ON s.winename = w.winename
WHEN NOT MATCHED BY TARGET THEN INSERT VALUES(s.winename, s.stock)
WHEN MATCHED AND w.stock != s.stock THEN UPDATE SET stock = s.stock
WHEN NOT MATCHED BY SOURCE THEN DELETE;
```

### COPY Examples
```sql
-- Copy from file
COPY country FROM '/usr1/proj/bray/sql/country_data';

-- Copy to file with CSV format
COPY country TO '/usr1/proj/bray/sql/country_data' WITH (FORMAT csv);

-- Copy from STDIN
COPY country FROM STDIN WITH (DELIMITER '|', NULL '');

-- Copy query result
COPY (SELECT * FROM country WHERE country_name LIKE 'A%') TO STDOUT;
```

### TRUNCATE Examples
```sql
-- Truncate single table
TRUNCATE bigtable;

-- Truncate multiple tables
TRUNCATE bigtable, fattable;

-- Truncate with RESTART IDENTITY
TRUNCATE bigtable RESTART IDENTITY;

-- Truncate with CASCADE
TRUNCATE othertable CASCADE;
```

---

## Key Limits and Constraints Summary

| Command | Key Constraint |
|---------|----------------|
| INSERT | Column count match, unique index for ON CONFLICT |
| UPDATE | Omitting WHERE affects ALL rows |
| DELETE | Omitting WHERE deletes ALL rows |
| MERGE | At least one WHEN clause, single action per row |
| COPY | Server-side file access required |
| TRUNCATE | ACCESS EXCLUSIVE lock, not MVCC-safe |

---

## See Also

- select-syntax.md (for query syntax)
- transaction-control.md (for transaction handling)
- table-definition.md (for CREATE TABLE constraints)
- `../testing/domains/mvcc-concurrency.md` (isolation × DML conflict, ON CONFLICT, FOR UPDATE)
- `../testing/version-delta/pg18-changelog.md` (MERGE RETURNING OLD/NEW, COPY ON_ERROR)