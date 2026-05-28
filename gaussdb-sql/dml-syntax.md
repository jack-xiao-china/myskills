---
name: gaussdb-dml-syntax
description: GaussDB/openGauss DML syntax reference for SELECT, INSERT, UPDATE, DELETE operations
type: reference
---

# GaussDB DML Syntax Reference

## SELECT Statement

### Basic Syntax
```sql
SELECT [ ALL | DISTINCT ] select_expression [, ... ]
    [ FROM from_item [, ... ] ]
    [ WHERE condition ]
    [ GROUP BY grouping_element [, ... ] ]
    [ HAVING condition ]
    [ { UNION | INTERSECT | EXCEPT } [ ALL | DISTINCT ] select ]
    [ ORDER BY order_expression [ ASC | DESC ] [ NULLS { FIRST | LAST } ] [, ... ] ]
    [ LIMIT { count | ALL } ]
    [ OFFSET start ]
    [ FOR { UPDATE | SHARE } [ OF table_name [, ... ] ] [ NOWAIT ] ];
```

### FROM Item Types
```sql
-- Table reference
table_name [ [ AS ] alias ] [ ( column_alias [, ... ] ) ]

-- Subquery
( select ) [ AS ] alias [ ( column_alias [, ... ] ) ]

-- Function call
function_name ( [ argument [, ... ] ] ) [ AS ] alias
    [ ( column_alias [, ... ] ) ]

-- JOIN
from_item join_type from_item [ ON join_condition | USING ( join_column [, ... ] ) ]
```

### Join Types
| Join | Description |
|------|-------------|
| INNER JOIN | Matching rows only |
| LEFT [ OUTER ] JOIN | All left + matching right |
| RIGHT [ OUTER ] JOIN | All right + matching left |
| FULL [ OUTER ] JOIN | All rows from both |
| CROSS JOIN | Cartesian product |
| NATURAL JOIN | Join on matching columns |

### Examples
```sql
-- Basic select
SELECT id, name FROM users WHERE is_active = TRUE;

-- With aliases
SELECT u.id, u.name AS user_name, o.total
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- Aggregation
SELECT user_id, COUNT(*) as order_count, SUM(total) as total_amount
FROM orders
GROUP BY user_id
HAVING COUNT(*) > 5
ORDER BY total_amount DESC
LIMIT 10;

-- Subquery in WHERE
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders WHERE total > 1000);

-- CTE (Common Table Expression)
WITH active_users AS (
    SELECT * FROM users WHERE is_active = TRUE
)
SELECT au.name, COUNT(o.id) as orders
FROM active_users au
LEFT JOIN orders o ON au.id = o.user_id
GROUP BY au.id, au.name;

-- UNION
SELECT name FROM customers
UNION
SELECT name FROM suppliers;

-- DISTINCT ON (GaussDB specific)
SELECT DISTINCT ON (user_id) user_id, order_date
FROM orders
ORDER BY user_id, order_date DESC;
```

## INSERT Statement

### Basic Syntax
```sql
INSERT INTO table_name [ ( column_name [, ... ] ) ]
    { DEFAULT VALUES
    | VALUES ( { expression | DEFAULT } [, ... ] ) [, ... ]
    | query };

-- With ON CONFLICT (upsert)
INSERT INTO table_name [ ( column_name [, ... ] ) ]
    { VALUES ( expression [, ... ] ) [, ... ] | query }
    [ ON CONFLICT [ conflict_target ] conflict_action ];
```

### Conflict Target
```sql
-- Column index
ON CONFLICT ( column_name [, ... ] )

-- Constraint name
ON CONFLICT ON CONSTRAINT constraint_name

-- No target (only for conflict_action = DO NOTHING)
ON CONFLICT
```

### Conflict Action
```sql
-- Do nothing
DO NOTHING

-- Update
DO UPDATE SET { column_name = expression } [, ... ]
    [ WHERE condition ]
```

### Examples
```sql
-- Single row
INSERT INTO users (name, email) VALUES ('John', 'john@example.com');

-- Multiple rows
INSERT INTO users (name, email) VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com');

-- With DEFAULT
INSERT INTO users (name, created_at) VALUES ('Jane', DEFAULT);

-- From query
INSERT INTO summary (user_id, order_count)
SELECT user_id, COUNT(*) FROM orders GROUP BY user_id;

-- Upsert (insert or update)
INSERT INTO users (id, name, email)
VALUES (1, 'John', 'john@example.com')
ON CONFLICT (id) DO UPDATE SET
    name = EXCLUDED.name,
    email = EXCLUDED.email;

-- Upsert with condition
INSERT INTO inventory (product_id, quantity)
VALUES (100, 50)
ON CONFLICT (product_id) DO UPDATE SET
    quantity = inventory.quantity + EXCLUDED.quantity
WHERE inventory.quantity < 100;
```

## UPDATE Statement

### Basic Syntax
```sql
UPDATE [ ONLY ] table_name [ * ] [ [ AS ] alias ]
    SET { column_name = { expression | DEFAULT } } [, ... ]
    [ FROM from_item [, ... ] ]
    [ WHERE condition ]
    [ RETURNING { * | output_expression [ AS output_name ] } [, ... ] ];
```

### Examples
```sql
-- Simple update
UPDATE users SET is_active = FALSE WHERE id = 10;

-- Multiple columns
UPDATE users SET name = 'New Name', updated_at = CURRENT_TIMESTAMP
WHERE email LIKE '%@old-domain.com';

-- With FROM (join)
UPDATE orders o
SET status = 'processed'
FROM users u
WHERE o.user_id = u.id AND u.is_active = TRUE;

-- With expression
UPDATE products
SET price = price * 1.1
WHERE category = 'premium';

-- RETURNING
UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 100
RETURNING quantity;

-- Update all rows (use carefully!)
UPDATE config SET value = 'default';
```

## DELETE Statement

### Basic Syntax
```sql
DELETE FROM [ ONLY ] table_name [ * ] [ [ AS ] alias ]
    [ USING from_item [, ... ] ]
    [ WHERE condition ]
    [ RETURNING { * | output_expression [ AS output_name ] } [, ... ] ];
```

### Examples
```sql
-- Simple delete
DELETE FROM users WHERE id = 10;

-- With condition
DELETE FROM orders WHERE created_at < '2020-01-01';

-- With USING (join)
DELETE FROM orders o
USING users u
WHERE o.user_id = u.id AND u.is_deleted = TRUE;

-- RETURNING
DELETE FROM temp_data
WHERE processed = TRUE
RETURNING id, data;

-- Delete all rows (truncate is faster)
DELETE FROM temp_table;
```

## TRUNCATE Statement

### Syntax
```sql
TRUNCATE [ TABLE ] [ ONLY ] table_name [, ... ]
    [ RESTART IDENTITY | CONTINUE IDENTITY ] [ CASCADE | RESTRICT ];
```

### Examples
```sql
-- Basic truncate
TRUNCATE TABLE temp_data;

-- Multiple tables
TRUNCATE logs, temp_data;

-- Reset sequences
TRUNCATE users RESTART IDENTITY;

-- Cascade to dependent tables
TRUNCATE orders CASCADE;
```

## MERGE INTO Statement

### Syntax
```sql
MERGE INTO target_table [ [ AS ] alias ]
    USING { source_table | ( source_query ) } [ [ AS ] alias ]
    ON merge_condition
    { WHEN MATCHED THEN
        { UPDATE SET { column = expression } [, ... ]
          | DELETE }
      WHEN NOT MATCHED THEN
        INSERT [ ( column [, ... ] ) ] VALUES ( expression [, ... ] )
    } [, ... ];
```

### Example
```sql
MERGE INTO customers c
USING new_customers n
ON c.email = n.email
WHEN MATCHED THEN
    UPDATE SET name = n.name, phone = n.phone
WHEN NOT MATCHED THEN
    INSERT (name, email, phone) VALUES (n.name, n.email, n.phone);
```

## COPY Statement

### Syntax (Import)
```sql
COPY table_name [ ( column_name [, ... ] ) ]
    FROM { 'filename' | STDIN }
    [ [ WITH ] ( copy_option [, ... ] ) ];
```

### Syntax (Export)
```sql
COPY { table_name [ ( column_name [, ... ] ) ] | ( query ) }
    TO { 'filename' | STDOUT }
    [ [ WITH ] ( copy_option [, ... ] ) ];
```

### Copy Options
| Option | Values | Description |
|--------|--------|-------------|
| FORMAT | text, csv, binary | File format |
| OIDS | boolean | Include OIDs |
| FREEZE | boolean | Pre-freeze rows |
| DELIMITER | character | Field delimiter (default: tab) |
| NULL | string | NULL representation |
| HEADER | boolean | CSV header row |
| QUOTE | character | Quote character (CSV) |
| ESCAPE | character | Escape character |
| FORCE_QUOTE | columns | Force quote these columns |
| FORCE_NOT_NULL | columns | Never treat as NULL |
| ENCODING | encoding name | File encoding |

### Examples
```sql
-- Import CSV
COPY users FROM '/data/users.csv'
WITH (FORMAT csv, HEADER true, DELIMITER ',');

-- Export to CSV
COPY (SELECT * FROM users WHERE is_active = TRUE)
TO '/output/active_users.csv'
WITH (FORMAT csv, HEADER true);

-- Import from STDIN
COPY users FROM STDIN WITH (FORMAT csv, HEADER true);
```

## LOCK Statement

### Syntax
```sql
LOCK TABLE table_name [, ... ]
    IN lock_mode MODE [ NOWAIT ];
```

### Lock Modes
| Mode | Description |
|------|-------------|
| ACCESS SHARE | Read only |
| ROW SHARE | SELECT FOR UPDATE/SHARE |
| ROW EXCLUSIVE | UPDATE, DELETE, INSERT |
| SHARE UPDATE EXCLUSIVE | VACUUM, ANALYZE |
| SHARE | Create index |
| SHARE ROW EXCLUSIVE | Exclusive share |
| EXCLUSIVE | Block most operations |
| ACCESS EXCLUSIVE | ALTER TABLE, DROP |

### Example
```sql
LOCK TABLE users IN EXCLUSIVE MODE NOWAIT;
```

## EXPLAIN Statement

### Syntax
```sql
EXPLAIN [ ( explain_option [, ... ] ) ] statement;

-- Execute and explain
EXPLAIN ANALYZE [ ( explain_option [, ... ] ) ] statement;
```

### Explain Options
| Option | Values | Description |
|--------|--------|-------------|
| ANALYZE | boolean | Execute and show actual times |
| VERBOSE | boolean | Show additional info |
| COSTS | boolean | Show estimated costs |
| BUFFERS | boolean | Show buffer usage |
| TIMING | boolean | Show timing info |
| FORMAT | text, xml, json, yaml | Output format |

### Example
```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'test@example.com';
EXPLAIN (FORMAT JSON) SELECT * FROM orders JOIN users ON orders.user_id = users.id;
```

## Common Validation Issues

| Issue | Example | Fix |
|-------|---------|-----|
| Ambiguous column | `SELECT id FROM users JOIN orders` | Use alias: `u.id` |
| Missing GROUP BY | `SELECT name, COUNT(*) FROM users` | Add `GROUP BY name` |
| Invalid ORDER BY in subquery | Subquery with ORDER BY | Remove or add LIMIT |
| Wrong join syntax | `FROM users, orders WHERE users.id = orders.user_id` | Use explicit JOIN |

## Performance Tips

### SELECT Optimization
```sql
-- Use EXISTS instead of IN for large subqueries
SELECT * FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- Use LIMIT with large result sets
SELECT * FROM large_table LIMIT 1000;

-- Index-friendly WHERE
SELECT * FROM orders WHERE user_id = 100;  -- Use indexed column

-- Avoid SELECT *
SELECT id, name FROM users;  -- Specify columns
```

### INSERT Optimization
```sql
-- Batch inserts
INSERT INTO users VALUES (...), (...), (...);

-- Use COPY for bulk load
COPY users FROM '/data/users.csv';

-- Disable triggers temporarily
ALTER TABLE users DISABLE TRIGGER ALL;
-- Insert data
ALTER TABLE users ENABLE TRIGGER ALL;
```

### UPDATE/DELETE Optimization
```sql
-- Use indexed columns in WHERE
UPDATE users SET is_active = FALSE WHERE email = 'specific@email.com';

-- Batch update with LIMIT
UPDATE large_table SET processed = TRUE
WHERE processed = FALSE AND id <= 1000;

-- Use truncate instead of delete all
TRUNCATE temp_table;  -- Faster than DELETE FROM temp_table
```

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\docs-master-docs\docs-master-docs\docs\en\sql_reference\`
- select.md
- insert.md
- update.md
- delete.md
- truncate.md
- merge_into.md
- copy.md
- lock.md
- explain.md