# Table Definition Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-createtable.html

---

## CREATE TABLE

**Purpose**: Define a new table

### Synopsis
```sql
CREATE [ [ GLOBAL | LOCAL ] { TEMPORARY | TEMP } | UNLOGGED ] TABLE [ IF NOT EXISTS ] table_name (
    [ { column_name data_type [ STORAGE { PLAIN | EXTERNAL | EXTENDED | MAIN | DEFAULT } ]
        [ COMPRESSION compression_method ] [ COLLATE collation ] [ column_constraint [ ... ] ]
      | table_constraint | LIKE source_table [ like_option ... ] } [, ... ]
    ]
) [ INHERITS ( parent_table [, ... ] ) ]
  [ PARTITION BY { RANGE | LIST | HASH } ( { column_name | ( expression ) } [ opclass ] [, ...] ) ]
  [ USING method ]
  [ WITH ( storage_parameter [= value] [, ... ] ) | WITHOUT OIDS ]
  [ ON COMMIT { PRESERVE ROWS | DELETE ROWS | DROP } ]
  [ TABLESPACE tablespace_name ]
```

### Column Constraint
```sql
[ CONSTRAINT constraint_name ] {
    NOT NULL [ NO INHERIT ] |
    NULL |
    CHECK ( expression ) [ NO INHERIT ] |
    DEFAULT default_expr |
    GENERATED ALWAYS AS ( generation_expr ) [ STORED | VIRTUAL ] |
    GENERATED { ALWAYS | BY DEFAULT } AS IDENTITY [ ( sequence_options ) ] |
    UNIQUE [ NULLS [ NOT ] DISTINCT ] index_parameters |
    PRIMARY KEY index_parameters |
    REFERENCES reftable [ ( refcolumn ) ] [ MATCH FULL | MATCH PARTIAL | MATCH SIMPLE ]
        [ ON DELETE referential_action ] [ ON UPDATE referential_action ]
} [ DEFERRABLE | NOT DEFERRABLE ] [ INITIALLY DEFERRED | INITIALLY IMMEDIATE ]
  [ ENFORCED | NOT ENFORCED ]
```

### Table Constraint
```sql
[ CONSTRAINT constraint_name ] {
    CHECK ( expression ) [ NO INHERIT ] |
    NOT NULL column_name [ NO INHERIT ] |
    UNIQUE [ NULLS [ NOT ] DISTINCT ] ( column_name [, ... ] ) index_parameters |
    PRIMARY KEY ( column_name [, ... ] ) index_parameters |
    EXCLUDE [ USING index_method ] ( exclude_element WITH operator [, ... ] ) index_parameters [ WHERE ( predicate ) ] |
    FOREIGN KEY ( column_name [, ... ] ) REFERENCES reftable [ ( refcolumn [, ... ] ) ]
        [ MATCH FULL | MATCH PARTIAL | MATCH SIMPLE ]
        [ ON DELETE referential_action ] [ ON UPDATE referential_action ]
} [ DEFERRABLE | NOT DEFERRABLE ] [ INITIALLY DEFERRED | INITIALLY IMMEDIATE ]
  [ ENFORCED | NOT ENFORCED ]
```

### Index Parameters
```sql
[ INCLUDE ( column_name [, ... ] ) ]
[ WITH ( storage_parameter [= value] [, ... ] ) ]
[ USING INDEX TABLESPACE tablespace_name ]
```

### Referential Actions
```sql
{ NO ACTION | RESTRICT | CASCADE | SET NULL [ ( column_name [, ... ] ) ] | SET DEFAULT [ ( column_name [, ... ] ) ] }
```

### LIKE Options
```sql
{ INCLUDING | EXCLUDING } { COMMENTS | COMPRESSION | CONSTRAINTS | DEFAULTS | GENERATED | IDENTITY | INDEXES | STATISTICS | STORAGE | ALL }
```

### Partition Bound Spec
```sql
-- List partition
IN ( partition_bound_expr [, ...] )

-- Range partition
FROM ( { partition_bound_expr | MINVALUE | MAXVALUE } [, ...] )
TO ( { partition_bound_expr | MINVALUE | MAXVALUE } [, ...] )

-- Hash partition
WITH ( MODULUS numeric_literal, REMAINDER numeric_literal )
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `TEMPORARY/TEMP` | Create temporary table (session-scoped) |
| `UNLOGGED` | Create unlogged table (not crash-safe, faster) |
| `IF NOT EXISTS` | Don't error if table already exists |
| `INHERITS` | Inherit from parent tables |
| `PARTITION BY` | Define partitioning strategy |
| `USING` | Table access method (default: heap) |
| `WITH` | Storage parameters |
| `ON COMMIT` | Behavior for temporary tables at transaction end |
| `TABLESPACE` | Tablespace for table storage |

### Constraints
| Constraint | Description |
|------------|-------------|
| `NOT NULL` | Column cannot be NULL |
| `CHECK` | Custom validation expression |
| `DEFAULT` | Default value for column |
| `GENERATED ALWAYS AS` | Generated (computed) column |
| `GENERATED AS IDENTITY` | Auto-increment column |
| `UNIQUE` | Unique values in column(s) |
| `PRIMARY KEY` | Unique + NOT NULL, table identifier |
| `REFERENCES/FOREIGN KEY` | Foreign key constraint |
| `EXCLUDE` | Exclusion constraint (e.g., no overlapping ranges) |

### Storage Modes
| Mode | Description |
|------|-------------|
| `PLAIN` | Inline, not compressible (fixed-length types) |
| `EXTENDED` | External, compressible (default for most) |
| `EXTERNAL` | External, not compressible |
| `MAIN` | Inline, compressible |

### Partitioning Strategies
| Strategy | Description | Key Requirement |
|----------|-------------|-----------------|
| `RANGE` | Range-based partitions | btree operator class |
| `LIST` | List of values | btree operator class, single column |
| `HASH` | Hash-based distribution | hash operator class |

---

## ALTER TABLE

**Purpose**: Change definition of a table

### Synopsis
```sql
ALTER TABLE [ IF EXISTS ] [ ONLY ] name [ * ] action [, ... ]
ALTER TABLE [ IF EXISTS ] [ ONLY ] name [ * ] RENAME [ COLUMN ] column_name TO new_column_name
ALTER TABLE [ IF EXISTS ] [ ONLY ] name [ * ] RENAME CONSTRAINT constraint_name TO new_constraint_name
ALTER TABLE [ IF EXISTS ] name RENAME TO new_name
ALTER TABLE [ IF EXISTS ] name SET SCHEMA new_schema
ALTER TABLE ALL IN TABLESPACE name [ OWNED BY role_name [, ... ] ] SET TABLESPACE new_tablespace [ NOWAIT ]
ALTER TABLE [ IF EXISTS ] name ATTACH PARTITION partition_name { FOR VALUES partition_bound_spec | DEFAULT }
ALTER TABLE [ IF EXISTS ] name DETACH PARTITION partition_name [ CONCURRENTLY | FINALIZE ]
```

### Actions
```sql
ADD [ COLUMN ] [ IF NOT EXISTS ] column_name data_type [ column_constraint [ ... ] ]
DROP [ COLUMN ] [ IF EXISTS ] column_name [ RESTRICT | CASCADE ]
ALTER [ COLUMN ] column_name [ SET DATA ] TYPE data_type [ COLLATE collation ] [ USING expression ]
ALTER [ COLUMN ] column_name SET DEFAULT expression
ALTER [ COLUMN ] column_name DROP DEFAULT
ALTER [ COLUMN ] column_name { SET | DROP } NOT NULL
ALTER [ COLUMN ] column_name SET EXPRESSION AS ( expression )
ALTER [ COLUMN ] column_name DROP EXPRESSION [ IF EXISTS ]
ALTER [ COLUMN ] column_name ADD GENERATED { ALWAYS | BY DEFAULT } AS IDENTITY [ ( sequence_options ) ]
ALTER [ COLUMN ] column_name { SET GENERATED { ALWAYS | BY DEFAULT } | SET sequence_option | RESTART [ [ WITH ] restart ] }
ALTER [ COLUMN ] column_name DROP IDENTITY [ IF EXISTS ]
ALTER [ COLUMN ] column_name SET STATISTICS { integer | DEFAULT }
ALTER [ COLUMN ] column_name SET ( attribute_option = value [, ... ] )
ALTER [ COLUMN ] column_name RESET ( attribute_option [, ... ] )
ALTER [ COLUMN ] column_name SET STORAGE { PLAIN | EXTERNAL | EXTENDED | MAIN | DEFAULT }
ALTER [ COLUMN ] column_name SET COMPRESSION compression_method
ADD table_constraint [ NOT VALID ]
ALTER CONSTRAINT constraint_name [ DEFERRABLE | NOT DEFERRABLE ] [ INITIALLY DEFERRED | INITIALLY IMMEDIATE ]
VALIDATE CONSTRAINT constraint_name
DROP CONSTRAINT [ IF EXISTS ] constraint_name [ RESTRICT | CASCADE ]
DISABLE TRIGGER [ trigger_name | ALL | USER ]
ENABLE TRIGGER [ trigger_name | ALL | USER ]
ENABLE REPLICA TRIGGER trigger_name
ENABLE ALWAYS TRIGGER trigger_name
CLUSTER ON index_name
SET WITHOUT CLUSTER
SET ACCESS METHOD { new_access_method | DEFAULT }
SET TABLESPACE new_tablespace
SET { LOGGED | UNLOGGED }
SET ( storage_parameter [= value] [, ... ] )
RESET ( storage_parameter [, ... ] )
INHERIT parent_table
NO INHERIT parent_table
OF type_name
NOT OF
OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
REPLICA IDENTITY { DEFAULT | USING INDEX index_name | FULL | NOTHING }
```

### Lock Levels
| Action | Lock Level |
|--------|------------|
| ADD COLUMN | ACCESS EXCLUSIVE |
| DROP COLUMN | ACCESS EXCLUSIVE |
| SET DATA TYPE | ACCESS EXCLUSIVE |
| SET/DROP DEFAULT | ACCESS EXCLUSIVE |
| SET/DROP NOT NULL | ACCESS EXCLUSIVE |
| SET STATISTICS | SHARE UPDATE EXCLUSIVE |
| SET ( attribute_option ) | SHARE UPDATE EXCLUSIVE |
| ADD FOREIGN KEY | SHARE ROW EXCLUSIVE |
| ADD constraint (other) | ACCESS EXCLUSIVE |
| VALIDATE CONSTRAINT | SHARE UPDATE EXCLUSIVE |
| ATTACH PARTITION | ACCESS EXCLUSIVE on partition, SHARE UPDATE EXCLUSIVE on parent |

---

## DROP TABLE

**Purpose**: Remove a table

### Synopsis
```sql
DROP TABLE [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Don't error if table doesn't exist |
| `name` | Table name to drop |
| `CASCADE` | Automatically drop dependent objects |
| `RESTRICT` | Refuse if dependent objects exist (default) |

---

## CREATE TABLE AS

**Purpose**: Create table from query result

### Synopsis
```sql
CREATE [ [ GLOBAL | LOCAL ] { TEMPORARY | TEMP } | UNLOGGED ] TABLE [ IF NOT EXISTS ] table_name
    [ ( column_name [, ...] ) ]
    [ USING method ]
    [ WITH ( storage_parameter [= value] [, ... ] ) | WITHOUT OIDS ]
    [ ON COMMIT { PRESERVE ROWS | DELETE ROWS | DROP } ]
    [ TABLESPACE tablespace_name ]
AS query
[ WITH [ NO ] DATA ]
```

---

## Examples

### Basic Table
```sql
CREATE TABLE films (
    code char(5) PRIMARY KEY,
    title varchar(40) NOT NULL,
    did integer NOT NULL,
    date_prod date,
    kind varchar(10),
    len interval hour to minute
);
```

### Table with Foreign Key
```sql
CREATE TABLE distributors (
    did integer PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    name varchar(40) NOT NULL CHECK (name <> '')
);

CREATE TABLE films (
    code char(5) PRIMARY KEY,
    title varchar(40),
    did integer REFERENCES distributors(did) ON DELETE CASCADE
);
```

### Table with Generated Column
```sql
CREATE TABLE people (
    height_cm numeric,
    height_in numeric GENERATED ALWAYS AS (height_cm / 2.54) STORED
);
```

### Partitioned Table
```sql
-- Create partitioned table
CREATE TABLE measurements (
    id integer,
    measurement_time timestamp
) PARTITION BY RANGE (measurement_time);

-- Create partitions
CREATE TABLE measurements_y2024 PARTITION OF measurements
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE measurements_y2025 PARTITION OF measurements
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
```

### Temporary Table
```sql
CREATE TEMP TABLE temp_results AS
SELECT * FROM main_table WHERE condition;
```

### ALTER TABLE Examples
```sql
-- Add column
ALTER TABLE distributors ADD COLUMN address varchar(30);

-- Drop column
ALTER TABLE distributors DROP COLUMN address RESTRICT;

-- Rename column
ALTER TABLE distributors RENAME COLUMN address TO city;

-- Change column type
ALTER TABLE distributors ALTER COLUMN address TYPE varchar(50);

-- Add constraint
ALTER TABLE distributors ADD CONSTRAINT dist_name_uniq UNIQUE (name);

-- Add foreign key (NOT VALID)
ALTER TABLE films ADD CONSTRAINT film_did_fkey
    FOREIGN KEY (did) REFERENCES distributors(did) NOT VALID;

-- Validate constraint later
ALTER TABLE films VALIDATE CONSTRAINT film_did_fkey;

-- Attach partition
ALTER TABLE measurements ATTACH PARTITION measurements_y2026
    FOR VALUES FROM ('2026-01-01') TO ('2027-01-01');

-- Detach partition
ALTER TABLE measurements DETACH PARTITION measurements_y2024;
```

---

## Key Constraints and Limits

### Identifier Limits
| Constraint | Limit |
|------------|-------|
| Table name | 63 bytes |
| Column name | 63 bytes |
| Constraint name | 63 bytes |
| Max columns | 1600 (practical limit) |
| Partition key columns | 32 max |

### Constraint Limits
| Constraint | Limit |
|------------|-------|
| NOT NULL per table | Unlimited |
| CHECK per table | Unlimited |
| UNIQUE/PRIMARY KEY | One PRIMARY KEY, multiple UNIQUE |
| FOREIGN KEY | Unlimited |
| EXCLUDE | Requires GiST/SP-GiST index |

### Partitioning Constraints
| Constraint | Description |
|------------|-------------|
| UNIQUE constraint | Must include all partition key columns |
| PRIMARY KEY | Must include all partition key columns |
| Foreign key in partition | Must reference same columns as parent |
| Range bounds | FROM inclusive, TO exclusive |

---

## See Also

- index-definition.md (for CREATE INDEX)
- data-modification.md (for INSERT, UPDATE, DELETE)
- select-syntax.md (for CREATE TABLE AS queries)
- `../testing/domains/datatypes.md` (column type equivalence classes & boundaries)
- `../testing/domains/partitioning.md` (PARTITION BY, ATTACH/DETACH, pruning)
- `../testing/domains/physical-storage.md` (STORAGE/COMPRESSION, TOAST)