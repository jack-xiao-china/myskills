---
name: gaussdb-ddl-syntax
description: GaussDB/openGauss DDL syntax reference for CREATE, ALTER, DROP operations
type: reference
---

# GaussDB DDL Syntax Reference

## Database Operations

### CREATE DATABASE
```sql
CREATE DATABASE database_name
    [ WITH ]
    [ OWNER [=] user_name ]
    [ TEMPLATE [=] template ]
    [ ENCODING [=] encoding ]
    [ LC_COLLATE [=] lc_collate ]
    [ LC_CTYPE [=] lc_ctype ]
    [ TABLESPACE [=] tablespace_name ]
    [ CONNECTION LIMIT [=] connlimit ];
```

**Example:**
```sql
CREATE DATABASE mydb
    ENCODING 'UTF8'
    LC_COLLATE 'en_US.UTF-8'
    LC_CTYPE 'en_US.UTF-8';
```

### ALTER DATABASE
```sql
ALTER DATABASE database_name
    { RENAME TO new_name
    | OWNER TO new_owner
    | SET TABLESPACE new_tablespace
    | SET configuration_parameter { TO | = } { value | DEFAULT }
    | RESET configuration_parameter };
```

### DROP DATABASE
```sql
DROP DATABASE [ IF EXISTS ] database_name;
```

## Schema Operations

### CREATE SCHEMA
```sql
CREATE SCHEMA schema_name
    [ AUTHORIZATION user_name ];
-- Or with elements
CREATE SCHEMA schema_name
    [ AUTHORIZATION user_name ]
    [ create_schema_element [ ... ] ];
```

**Example:**
```sql
CREATE SCHEMA app_schema;
CREATE SCHEMA app_schema AUTHORIZATION app_user;
```

### ALTER SCHEMA
```sql
ALTER SCHEMA schema_name
    { RENAME TO new_name
    | OWNER TO new_owner };
```

### DROP SCHEMA
```sql
DROP SCHEMA [ IF EXISTS ] schema_name
    [ CASCADE | RESTRICT ];
```

## Table Operations

### CREATE TABLE
```sql
CREATE TABLE [ IF NOT EXISTS ] table_name (
    { column_name data_type [ column_constraint [ ... ] ]
      | table_constraint
      | LIKE source_table [ like_option [ ... ] ] }
    [, ... ]
)
[ WITH ( storage_parameter [=] value [, ... ] ) ]
[ ON COMMIT { PRESERVE ROWS | DELETE ROWS | DROP } ]
[ TABLESPACE tablespace_name ]
[ DISTRIBUTE BY { HASH ( column_name [, ... ] ) | ROUNDROBIN | REPLICATION | RANGE ( column_name [, ... ] ) | LIST ( column_name [, ... ] ) } [ NODES ( node_name [, ... ] ) ] ];

-- Column constraints
[ CONSTRAINT constraint_name ]
{ NOT NULL
  | NULL
  | DEFAULT default_expr
  | UNIQUE [ index_parameters ]
  | PRIMARY KEY [ index_parameters ]
  | CHECK ( expression )
  | REFERENCES reftable [ ( refcolumn ) ]
    [ ON DELETE action ] [ ON UPDATE action ] }
[ DEFERRABLE | NOT DEFERRABLE ] [ INITIALLY DEFERRED | INITIALLY IMMEDIATE ];

-- Table constraints
[ CONSTRAINT constraint_name ]
{ CHECK ( expression )
  | UNIQUE ( column_name [, ... ] ) [ index_parameters ]
  | PRIMARY KEY ( column_name [, ... ] ) [ index_parameters ]
  | FOREIGN KEY ( column_name [, ... ] )
    REFERENCES reftable [ ( refcolumn [, ... ] ) ]
    [ ON DELETE action ] [ ON UPDATE action ] }
```

**Example:**
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    CONSTRAINT email_check CHECK (email LIKE '%@%.%')
);

CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    total DECIMAL(10,2) NOT NULL CHECK (total >= 0),
    status VARCHAR(20) DEFAULT 'pending'
);
```

### CREATE TABLE AS (CTAS)
```sql
CREATE TABLE table_name
    [ WITH ( storage_parameter [=] value [, ... ] ) ]
    [ TABLESPACE tablespace_name ]
    AS query
    [ WITH [ NO ] DATA ];
```

**Example:**
```sql
CREATE TABLE summary AS
SELECT user_id, COUNT(*) as order_count
FROM orders GROUP BY user_id;
```

### ALTER TABLE
```sql
ALTER TABLE [ IF EXISTS ] table_name
    { ADD [ COLUMN ] column_name data_type [ column_constraint [ ... ] ]
    | DROP [ COLUMN ] [ IF EXISTS ] column_name [ CASCADE | RESTRICT ]
    | ALTER [ COLUMN ] column_name
        { SET DEFAULT default_expr
        | DROP DEFAULT
        | SET NOT NULL
        | DROP NOT NULL
        | SET STATISTICS integer
        | SET ( storage_parameter = value )
        | RESET ( storage_parameter )
        | TYPE data_type [ USING expression ] }
    | RENAME [ COLUMN ] column_name TO new_column_name
    | ADD table_constraint
    | DROP CONSTRAINT [ IF EXISTS ] constraint_name [ CASCADE | RESTRICT ]
    | RENAME TO new_table_name
    | SET SCHEMA new_schema
    | OWNER TO new_owner
    | SET TABLESPACE new_tablespace };
```

**Example:**
```sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
ALTER TABLE users ALTER COLUMN email SET NOT NULL;
ALTER TABLE users DROP COLUMN phone;
ALTER TABLE users RENAME TO customers;
```

### DROP TABLE
```sql
DROP TABLE [ IF EXISTS ] table_name [, ... ]
    [ CASCADE | RESTRICT ];
```

## Partitioned Tables

### CREATE TABLE PARTITION (Range Partition)
```sql
CREATE TABLE table_name (
    column_definition [, ... ]
) PARTITION BY RANGE ( partition_column )
    [ INTERVAL ( interval_value ) ]
( PARTITION partition_name VALUES LESS THAN ( value ) [, ... ] );
```

**Example:**
```sql
CREATE TABLE orders_partitioned (
    id BIGINT,
    order_date DATE,
    amount DECIMAL(10,2)
) PARTITION BY RANGE (order_date)
(
    PARTITION p2024q1 VALUES LESS THAN ('2024-04-01'),
    PARTITION p2024q2 VALUES LESS THAN ('2024-07-01'),
    PARTITION p2024q3 VALUES LESS THAN ('2024-10-01'),
    PARTITION p2024q4 VALUES LESS THAN ('2025-01-01')
);
```

### CREATE TABLE PARTITION (List Partition)
```sql
CREATE TABLE table_name (
    column_definition [, ... ]
) PARTITION BY LIST ( partition_column )
( PARTITION partition_name VALUES ( value [, ... ] ) [, ... ] );
```

### ALTER TABLE PARTITION
```sql
ALTER TABLE table_name
    { ADD PARTITION partition_name VALUES ( value_spec )
    | DROP PARTITION partition_name
    | RENAME PARTITION partition_name TO new_name
    | MERGE PARTITIONS partition_name [, ... ] INTO new_partition
    | SPLIT PARTITION partition_name AT ( value ) INTO ( new_p1, new_p2 ) };
```

## Index Operations

### CREATE INDEX
```sql
CREATE [ UNIQUE ] INDEX [ IF NOT EXISTS ] index_name
    ON table_name [ USING method ]
    ( { column_name | ( expression ) } [ COLLATE collation ]
      [ opclass ] [ ASC | DESC ] [ NULLS { FIRST | LAST } ] [, ... ] )
    [ WITH ( storage_parameter [=] value [, ... ] ) ]
    [ TABLESPACE tablespace_name ];
```

**Index Methods:**
- btree (default) - Equality and range queries
- hash - Equality queries only
- gin - Array, JSON, full-text
- gist - Geometric, full-text
- brin - Large tables, range queries

**Example:**
```sql
CREATE INDEX idx_users_email ON users(email);
CREATE UNIQUE INDEX idx_users_username ON users(username);
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at DESC);
CREATE INDEX idx_data_json ON data USING gin (json_column);
```

### ALTER INDEX
```sql
ALTER INDEX index_name
    { RENAME TO new_name
    | SET TABLESPACE new_tablespace
    | SET ( storage_parameter [=] value )
    | RESET ( storage_parameter ) };
```

### DROP INDEX
```sql
DROP INDEX [ IF EXISTS ] index_name [, ... ]
    [ CASCADE | RESTRICT ];
```

### REINDEX
```sql
REINDEX { INDEX | TABLE | DATABASE | SYSTEM } name;
```

## View Operations

### CREATE VIEW
```sql
CREATE [ OR REPLACE ] VIEW view_name
    [ ( column_name [, ... ] ) ]
    AS query;
```

**Example:**
```sql
CREATE VIEW active_users AS
SELECT id, username, email FROM users WHERE is_active = TRUE;

CREATE OR REPLACE VIEW user_orders AS
SELECT u.username, COUNT(o.id) as order_count
FROM users u JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.username;
```

### ALTER VIEW
```sql
ALTER VIEW view_name
    { RENAME TO new_name
    | SET SCHEMA new_schema
    | OWNER TO new_owner };
```

### DROP VIEW
```sql
DROP VIEW [ IF EXISTS ] view_name [, ... ]
    [ CASCADE | RESTRICT ];
```

## Materialized View Operations

### CREATE MATERIALIZED VIEW
```sql
CREATE MATERIALIZED VIEW [ IF NOT EXISTS ] mv_name
    [ WITH ( storage_parameter [=] value [, ... ] ) ]
    [ TABLESPACE tablespace_name ]
    AS query
    [ WITH [ NO ] DATA ];
```

**Example:**
```sql
CREATE MATERIALIZED VIEW sales_summary AS
SELECT product_id, SUM(quantity) as total_qty, SUM(amount) as total
FROM sales GROUP BY product_id
WITH DATA;
```

### REFRESH MATERIALIZED VIEW
```sql
REFRESH MATERIALIZED VIEW [ CONCURRENTLY ] mv_name
    [ WITH [ NO ] DATA ];
```

### DROP MATERIALIZED VIEW
```sql
DROP MATERIALIZED VIEW [ IF EXISTS ] mv_name
    [ CASCADE | RESTRICT ];
```

## Function Operations

### CREATE FUNCTION
```sql
CREATE [ OR REPLACE ] FUNCTION function_name
    ( [ { argname argtype | argtype } [ { DEFAULT | = } default_expr ] [, ... ] ] )
    RETURNS rettype [ RETURNS NULL ON NULL INPUT | CALLED ON NULL INPUT ]
    { LANGUAGE lang_name
      | TRANSFORM { FOR TYPE type_name } [, ... ]
      | WINDOW
      | IMMUTABLE | STABLE | VOLATILE
      | LEAKPROOF | NOT LEAKPROOF
      | CALLED ON NULL INPUT | RETURNS NULL ON NULL INPUT | STRICT
      | [ EXTERNAL ] SECURITY INVOKER | [ EXTERNAL ] SECURITY DEFINER
      | COST execution_cost
      | ROWS result_rows
      | SUPPORT support_function
      | SET configuration_parameter { TO | = } { value | DEFAULT }
      | RESET configuration_parameter
    } [ ... ]
    AS 'definition'
    | AS 'obj_file', 'link_symbol';
```

**Example:**
```sql
CREATE FUNCTION add_numbers(a INTEGER, b INTEGER)
RETURNS INTEGER AS $$
BEGIN
    RETURN a + b;
END;
$$ LANGUAGE plpgsql;

CREATE FUNCTION get_user_by_email(email VARCHAR)
RETURNS TABLE(id INTEGER, username VARCHAR) AS $$
BEGIN
    RETURN QUERY SELECT id, username FROM users WHERE users.email = email;
END;
$$ LANGUAGE plpgsql STABLE;
```

### ALTER FUNCTION
```sql
ALTER FUNCTION function_name [ ( [ argtype [, ... ] ] ) ]
    { RENAME TO new_name
    | OWNER TO new_owner
    | SET SCHEMA new_schema
    | [ EXTERNAL ] SECURITY INVOKER | [ EXTERNAL ] SECURITY DEFINER };
```

### DROP FUNCTION
```sql
DROP FUNCTION [ IF EXISTS ] function_name
    [ ( [ argtype [, ... ] ] ) ]
    [ CASCADE | RESTRICT ];
```

## Stored Procedure Operations

### CREATE PROCEDURE
```sql
CREATE [ OR REPLACE ] PROCEDURE procedure_name
    ( [ { argname argtype | argtype } [ { DEFAULT | = } default_expr ] [, ... ] ] )
    { LANGUAGE lang_name
      | TRANSFORM { FOR TYPE type_name } [, ... ]
      | [ EXTERNAL ] SECURITY INVOKER | [ EXTERNAL ] SECURITY DEFINER
      | COST execution_cost
      | ROWS result_rows
      | SET configuration_parameter { TO | = } { value | DEFAULT }
      | RESET configuration_parameter
    } [ ... ]
    AS 'definition'
    | AS 'obj_file', 'link_symbol';
```

**Example:**
```sql
CREATE PROCEDURE transfer_money(
    from_account INTEGER,
    to_account INTEGER,
    amount DECIMAL(10,2)
) AS $$
BEGIN
    UPDATE accounts SET balance = balance - amount WHERE id = from_account;
    UPDATE accounts SET balance = balance + amount WHERE id = to_account;
    COMMIT;
END;
$$ LANGUAGE plpgsql;
```

### DROP PROCEDURE
```sql
DROP PROCEDURE [ IF EXISTS ] procedure_name
    [ ( [ argtype [, ... ] ] ) ]
    [ CASCADE | RESTRICT ];
```

## Trigger Operations

### CREATE TRIGGER
```sql
CREATE [ CONSTRAINT ] TRIGGER trigger_name
    { BEFORE | AFTER | INSTEAD OF }
    { event [ OR event ] }
    ON table_name
    [ FROM referenced_table_name ]
    [ NOT DEFERRABLE | [ DEFERRABLE ] { INITIALLY IMMEDIATE | INITIALLY DEFERRED } ]
    [ FOR [ EACH ] { ROW | STATEMENT } ]
    [ WHEN ( condition ) ]
    EXECUTE { FUNCTION | PROCEDURE } function_name ( arguments );

-- event: INSERT, UPDATE [ OF column_name [, ... ] ], DELETE, TRUNCATE
```

**Example:**
```sql
CREATE TRIGGER update_timestamp
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at();

CREATE FUNCTION update_updated_at() RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### ALTER TRIGGER
```sql
ALTER TRIGGER trigger_name ON table_name
    { RENAME TO new_name
    | SET SCHEMA new_schema };
```

### DROP TRIGGER
```sql
DROP TRIGGER [ IF EXISTS ] trigger_name ON table_name
    [ CASCADE | RESTRICT ];
```

## Sequence Operations

### CREATE SEQUENCE
```sql
CREATE [ TEMPORARY | TEMP ] SEQUENCE [ IF NOT EXISTS ] sequence_name
    [ INCREMENT [ BY ] increment ]
    [ MINVALUE minvalue | NO MINVALUE ]
    [ MAXVALUE maxvalue | NO MAXVALUE ]
    [ START [ WITH ] start ]
    [ CACHE cache ]
    [ [ NO ] CYCLE ]
    [ OWNED BY { table_name.column_name | NONE } ];
```

**Example:**
```sql
CREATE SEQUENCE order_seq
    INCREMENT 1
    START 1000
    MINVALUE 1000
    MAXVALUE 999999
    CACHE 10;

-- Use sequence
SELECT nextval('order_seq');
SELECT currval('order_seq');
SELECT setval('order_seq', 5000);
```

### ALTER SEQUENCE
```sql
ALTER SEQUENCE sequence_name
    { INCREMENT [ BY ] increment
    | MINVALUE minvalue | NO MINVALUE
    | MAXVALUE maxvalue | NO MAXVALUE
    | START [ WITH ] start
    | RESTART [ WITH ] restart
    | CACHE cache
    | [ NO ] CYCLE
    | OWNED BY { table_name.column_name | NONE }
    | RENAME TO new_name
    | SET SCHEMA new_schema };
```

### DROP SEQUENCE
```sql
DROP SEQUENCE [ IF EXISTS ] sequence_name [, ... ]
    [ CASCADE | RESTRICT ];
```

## Type Operations

### CREATE TYPE (Composite)
```sql
CREATE TYPE type_name AS
    ( attribute_name data_type [, ... ] );
```

**Example:**
```sql
CREATE TYPE address_type AS (
    street VARCHAR(100),
    city VARCHAR(50),
    state VARCHAR(20),
    zip VARCHAR(10)
);

CREATE TABLE contacts (
    id INTEGER,
    address address_type
);
```

### CREATE TYPE (Enum)
```sql
CREATE TYPE type_name AS ENUM
    ( 'label1' [, 'label2' [, ... ] ] );
```

**Example:**
```sql
CREATE TYPE status_type AS ENUM ('pending', 'approved', 'rejected', 'completed');
```

### DROP TYPE
```sql
DROP TYPE [ IF EXISTS ] type_name [, ... ]
    [ CASCADE | RESTRICT ];
```

## Common Validation Issues

| Issue | Example | Fix |
|-------|---------|-----|
| Missing IF EXISTS | `DROP TABLE users` | `DROP TABLE IF EXISTS users` |
| Wrong constraint order | Inline FK before PK | Define constraints after columns |
| Invalid partition range | Overlapping ranges | Ensure non-overlapping partition values |
| Missing function language | `AS '...'` | Add `LANGUAGE plpgsql` |

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\docs-master-docs\docs-master-docs\docs\en\sql_reference\`
- create_database.md
- create_table.md
- alter_table.md
- create_index.md
- create_function.md
- create_procedure.md
- create_trigger.md