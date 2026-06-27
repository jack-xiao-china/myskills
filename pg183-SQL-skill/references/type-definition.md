# Data Type Definition Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-createtype.html

---

## CREATE TYPE

**Purpose**: Define a new data type

### Synopsis

#### Composite Type
```sql
CREATE TYPE name AS ( [ attribute_name data_type [ COLLATE collation ] [, ... ] ] )
```

#### Enumerated Type
```sql
CREATE TYPE name AS ENUM ( [ 'label' [, ... ] ] )
```

#### Range Type
```sql
CREATE TYPE name AS RANGE (
    SUBTYPE = subtype
    [ , SUBTYPE_OPCLASS = subtype_operator_class ]
    [ , COLLATION = collation ]
    [ , CANONICAL = canonical_function ]
    [ , SUBTYPE_DIFF = subtype_diff_function ]
    [ , MULTIRANGE_TYPE_NAME = multirange_type_name ]
)
```

#### Base Type
```sql
CREATE TYPE name (
    INPUT = input_function,
    OUTPUT = output_function
    [ , RECEIVE = receive_function ]
    [ , SEND = send_function ]
    [ , TYPMOD_IN = type_modifier_input_function ]
    [ , TYPMOD_OUT = type_modifier_output_function ]
    [ , ANALYZE = analyze_function ]
    [ , SUBSCRIPT = subscript_function ]
    [ , INTERNALLENGTH = { internallength | VARIABLE } ]
    [ , PASSEDBYVALUE ]
    [ , ALIGNMENT = alignment ]
    [ , STORAGE = storage ]
    [ , LIKE = like_type ]
    [ , CATEGORY = category ]
    [ , PREFERRED = preferred ]
    [ , DEFAULT = default ]
    [ , ELEMENT = element ]
    [ , DELIMITER = delimiter ]
    [ , COLLATABLE = collatable ]
)
```

#### Shell Type (Placeholder)
```sql
CREATE TYPE name
```

### Type Categories
| Category | Description | Use Case |
|----------|-------------|----------|
| Composite | Row type with multiple attributes | Function arguments, return values |
| Enum | List of named values | Status fields, categories |
| Range | Range of values (with bounds) | Time ranges, numeric intervals |
| Base | Low-level scalar type | Custom data types |
| Shell | Placeholder for forward reference | Creating range/base types |

### Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Type name (63 bytes max, schema-qualified) |
| `attribute_name` | Column name for composite type |
| `data_type` | Existing data type for attribute |
| `label` | Enum value label (< NAMEDATALEN bytes) |
| `subtype` | Element type for range |
| `subtype_operator_class` | B-tree operator class for subtype |
| `canonical_function` | Canonicalization function for range |
| `subtype_diff_function` | Difference function for GiST indexing |
| `input_function` | Converts external text to internal form (required) |
| `output_function` | Converts internal to external text (required) |
| `receive_function` | Converts external binary to internal |
| `send_function` | Converts internal to external binary |
| `internallength` | Internal size in bytes or VARIABLE |
| `PASSEDBYVALUE` | Pass by value (fixed-length ≤ Datum size) |
| `alignment` | Storage alignment: char, int2, int4, double |
| `storage` | TOAST strategy: plain, extended, external, main |
| `category` | Type category code (single ASCII char) |
| `preferred` | Preferred within category (default: false) |
| `ELEMENT` | Element type for fixed-length arrays |
| `DELIMITER` | Array delimiter character (default: comma) |
| `COLLATABLE` | Type can use collation (default: false) |

### Key Constraints

#### Composite Type
- Must have `USAGE` privilege on all attribute types
- Type name must be distinct from any existing type, domain, or table

#### Enum Type
- Each label must be < NAMEDATALEN bytes (64 bytes standard)
- Can create with zero labels (add later with ALTER TYPE)
- Labels are case-sensitive

#### Range Type
- Subtype must have b-tree operator class
- Canonical function needed for canonical forms
- Shell type required for forward reference when creating canonical function
- Multirange type automatically created

#### Base Type
- **Superuser required** (erroneous definition can crash server)
- `input_function` and `output_function` are required
- Shell type needed for forward reference
- `PASSEDBYVALUE` only for fixed-length ≤ Datum size (4/8 bytes)
- Variable-length types must have alignment ≥ 4
- Creating base type grants public execute on all I/O functions

---

## ALTER TYPE

**Purpose**: Change the definition of a type

### Synopsis
```sql
ALTER TYPE name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER TYPE name RENAME TO new_name
ALTER TYPE name SET SCHEMA new_schema
ALTER TYPE name RENAME ATTRIBUTE attribute_name TO new_attribute_name [ CASCADE | RESTRICT ]
ALTER TYPE name action [, ... ]
ALTER TYPE name ADD VALUE [ IF NOT EXISTS ] new_enum_value [ { BEFORE | AFTER } neighbor_enum_value ]
ALTER TYPE name RENAME VALUE existing_enum_value TO new_enum_value
ALTER TYPE name SET ( property = value [, ... ] )

where action is one of:
    ADD ATTRIBUTE attribute_name data_type [ COLLATE collation ] [ CASCADE | RESTRICT ]
    DROP ATTRIBUTE [ IF EXISTS ] attribute_name [ CASCADE | RESTRICT ]
    ALTER ATTRIBUTE attribute_name [ SET DATA ] TYPE data_type [ COLLATE collation ] [ CASCADE | RESTRICT ]
```

### SET Properties for Base Types
| Property | Description | Privilege |
|----------|-------------|-----------|
| `RECEIVE` | Binary input function or NONE | Superuser |
| `SEND` | Binary output function or NONE | Superuser |
| `TYPMOD_IN` | Type modifier input function or NONE | Superuser |
| `TYPMOD_OUT` | Type modifier output function or NONE | Superuser |
| `ANALYZE` | Statistics collection function or NONE | Superuser |
| `SUBSCRIPT` | Subscripting handler function or NONE | Superuser |
| `STORAGE` | TOAST strategy (cannot change to plain) | Superuser for non-plain |

### Key Constraints
- Must own the type to alter it
- `SET SCHEMA` requires `CREATE` privilege on new schema
- `ADD ATTRIBUTE`, `DROP ATTRIBUTE`, `ALTER ATTRIBUTE` only for composite types
- `ADD VALUE`, `RENAME VALUE` only for enum types
- Enum value addition cannot be inside transaction block (in production)
- Storage cannot be changed to `plain` from other settings

---

## DROP TYPE

**Purpose**: Remove a data type

### Synopsis
```sql
DROP TYPE [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Don't error if type doesn't exist |
| `name` | Type name (schema-qualified) |
| `CASCADE` | Automatically drop dependent objects |
| `RESTRICT` | Refuse if dependent objects exist (default) |

### Key Constraints
- Must own the type
- Array type is automatically dropped when element type is dropped

---

## CREATE DOMAIN

**Purpose**: Define a new domain (constrained data type)

### Synopsis
```sql
CREATE DOMAIN name [ AS ] data_type
    [ COLLATE collation ]
    [ DEFAULT expression ]
    [ domain_constraint [ ... ] ]

where domain_constraint is:
    [ CONSTRAINT constraint_name ] { NOT NULL | NULL | CHECK (expression) }
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Domain name (schema-qualified) |
| `data_type` | Underlying data type (can include array specifiers) |
| `collation` | Collation for domain (type must be collatable) |
| `DEFAULT expression` | Default value (variable-free, no subqueries) |
| `NOT NULL` | Prevent NULL values |
| `CHECK (expression)` | Validation constraint (use `VALUE` to refer to value) |

### Key Constraints
- Must have `USAGE` privilege on underlying type
- Domain name unique among types and domains in schema
- CHECK constraints cannot contain subqueries
- CHECK should use `VALUE` keyword
- NULL values can bypass NOT NULL in outer joins, empty sub-SELECTs
- Best practice: allow NULL in domain, use column NOT NULL instead

---

## ALTER DOMAIN

**Purpose**: Change the definition of a domain

### Synopsis
```sql
ALTER DOMAIN name { SET DEFAULT expression | DROP DEFAULT }
ALTER DOMAIN name { SET NOT NULL | DROP NOT NULL }
ALTER DOMAIN name ADD domain_constraint [ NOT VALID ]
ALTER DOMAIN name DROP CONSTRAINT [ IF EXISTS ] constraint_name [ RESTRICT | CASCADE ]
ALTER DOMAIN name VALIDATE CONSTRAINT constraint_name
ALTER DOMAIN name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER DOMAIN name RENAME TO new_name
ALTER DOMAIN name SET SCHEMA new_schema
```

### Key Constraints
- Must own the domain
- `SET NOT NULL` may fail if existing NULL values exist
- `ADD CONSTRAINT` with `NOT VALID` skips existing data check
- `VALIDATE CONSTRAINT` checks existing data

---

## DROP DOMAIN

**Purpose**: Remove a domain

### Synopsis
```sql
DROP DOMAIN [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

---

## CREATE CAST

**Purpose**: Define a new type conversion

### Synopsis
```sql
CREATE CAST (source_type AS target_type)
    WITH FUNCTION function_name (argument_type [, ...])
    [ AS ASSIGNMENT | AS IMPLICIT ]

CREATE CAST (source_type AS target_type)
    WITHOUT FUNCTION
    [ AS ASSIGNMENT | AS IMPLICIT ]

CREATE CAST (source_type AS target_type)
    WITH INOUT
    [ AS ASSIGNMENT | AS IMPLICIT ]
```

### Cast Types
| Type | Description | Invocation |
|------|-------------|------------|
| Explicit | Requires explicit CAST/:: syntax | User-specified |
| Assignment | Implicit in assignment contexts | INSERT, SET, function args |
| Implicit | Implicit in any context | Expressions, comparisons |

### Key Constraints
- Must own source or target type, and `USAGE` on the other
- `WITHOUT FUNCTION` (binary coercible) requires superuser
- Cannot create cast with identical source/target (unless multi-arg function)
- I/O cast (`WITH INOUT`) uses type's output/input functions
- Cast to/from domain has no effect (uses underlying type casts)

---

## DROP CAST

**Purpose**: Remove a cast

### Synopsis
```sql
DROP CAST [ IF EXISTS ] (source_type AS target_type) [ CASCADE | RESTRICT ]
```

### Key Constraints
- Must own source or target type
- CASCADE/RESTRICT have no effect (no dependencies on casts)

---

## Examples

### Composite Type
```sql
CREATE TYPE compfoo AS (f1 int, f2 text);

CREATE FUNCTION getfoo() RETURNS SETOF compfoo AS $$ 
    SELECT fooid, fooname FROM foo
$$ LANGUAGE SQL;
```

### Enum Type
```sql
CREATE TYPE bug_status AS ENUM ('new', 'open', 'closed');

CREATE TABLE bug (
    id serial,
    description text,
    status bug_status
);

-- Add new enum value
ALTER TYPE bug_status ADD VALUE 'in_progress' AFTER 'open';
```

### Range Type
```sql
-- Create shell type first for forward reference
CREATE TYPE float8_range;

-- Create canonical function (if needed)
CREATE FUNCTION float8_range_canonical(float8_range) 
    RETURNS float8_range AS ... ;

-- Create the range type
CREATE TYPE float8_range AS RANGE (
    subtype = float8,
    subtype_diff = float8mi,
    canonical = float8_range_canonical
);
```

### Base Type
```sql
-- Create shell type
CREATE TYPE box;

-- Create I/O functions
CREATE FUNCTION box_in(cstring) RETURNS box AS ... ;
CREATE FUNCTION box_out(box) RETURNS cstring AS ... ;

-- Define the base type
CREATE TYPE box (
    INTERNALLENGTH = 16,
    INPUT = box_in,
    OUTPUT = box_out,
    ALIGNMENT = double,
    STORAGE = plain
);
```

### Domain
```sql
CREATE DOMAIN us_postal_code AS TEXT
    CHECK(VALUE ~ '^\d{5}$' OR VALUE ~ '^\d{5}-\d{4}$');

CREATE TABLE us_snail_addy (
    address_id SERIAL PRIMARY KEY,
    postal us_postal_code NOT NULL
);
```

### Cast
```sql
-- Cast with function (assignment implicit)
CREATE CAST (bigint AS int4) 
    WITH FUNCTION int4(bigint) AS ASSIGNMENT;

-- Binary coercible cast (superuser)
CREATE CAST (text AS bytea) WITHOUT FUNCTION AS IMPLICIT;
```

---

## Key Limits and Constraints Summary

| Constraint | Limit |
|------------|-------|
| Type name length | 63 bytes (NAMEDATALEN - 1) |
| Enum label length | < NAMEDATALEN bytes (64 standard) |
| PASSEDBYVALUE size | ≤ Datum size (4/8 bytes depending on platform) |
| Variable-length alignment | ≥ int4 (4 bytes) |
| Base type creation | Superuser required |
| Enum value addition | Cannot be in transaction block |
| Storage change | Cannot change to plain from other |

### Type Categories
| Code | Category |
|------|----------|
| A | Array types |
| B | Boolean types |
| C | Composite types |
| D | Date/time types |
| E | Enum types |
| G | Geometric types |
| I | Integer types |
| N | Numeric types |
| S | String types |
| T | Time types |
| U | User-defined types |
| V | Bit string types |
| X | Unknown type |

---

## See Also

- table-definition.md (for column types)
- object-definition.md (for functions used in types)
- security-access.md (for type ownership privileges)
- `../testing/domains/type-conversion.md` (implicit/assignment/explicit cast, preferred types, overload resolution)
- `../testing/domains/datatypes.md` (type behavior equivalence classes)