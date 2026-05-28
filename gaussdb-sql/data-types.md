---
name: gaussdb-data-types
description: GaussDB/openGauss data type reference for column definitions and type conversion
type: reference
---

# GaussDB Data Types Reference

## Numeric Types

| Type | Range | Storage | Use Case |
|------|-------|---------|----------|
| SMALLINT | -32,768 to 32,767 | 2 bytes | Small counters |
| INTEGER | -2^31 to 2^31-1 | 4 bytes | General integers |
| BIGINT | -2^63 to 2^63-1 | 8 bytes | Large IDs, counts |
| DECIMAL(p,s) | User-defined | Variable | Money, precision |
| NUMERIC(p,s) | Same as DECIMAL | Variable | Precision required |
| REAL | -1E37 to 1E37 | 4 bytes | Approximate floats |
| DOUBLE PRECISION | -1E308 to 1E308 | 8 bytes | Scientific calculations |
| SMALLSERIAL | Auto 1 to 32,767 | 2 bytes | Auto-increment small |
| SERIAL | Auto 1 to 2^31-1 | 4 bytes | Auto-increment ID |
| BIGSERIAL | Auto 1 to 2^63-1 | 8 bytes | Large auto-increment |

**Syntax Example:**
```sql
CREATE TABLE numeric_example (
    small_val SMALLINT,
    int_val INTEGER DEFAULT 0,
    big_val BIGINT NOT NULL,
    money_val DECIMAL(10,2),
    float_val REAL,
    id SERIAL PRIMARY KEY
);
```

## Character Types

| Type | Description | Max Length |
|------|-------------|------------|
| CHAR(n) | Fixed-length, space-padded | n bytes |
| VARCHAR(n) | Variable-length | n bytes |
| VARCHAR | Variable-length, unlimited | ~1GB |
| TEXT | Variable-length, unlimited | ~1GB |
| BPCHAR | Internal fixed-length | - |

**Syntax Example:**
```sql
CREATE TABLE char_example (
    code CHAR(10),           -- Fixed 10 chars
    name VARCHAR(100),       -- Max 100 chars
    description TEXT         -- Unlimited
);
```

## Date/Time Types

| Type | Description | Format |
|------|-------------|--------|
| DATE | Calendar date | YYYY-MM-DD |
| TIME | Time of day | HH:MM:SS |
| TIMETZ | Time with timezone | HH:MM:SS+TZ |
| TIMESTAMP | Date and time | YYYY-MM-DD HH:MM:SS |
| TIMESTAMPTZ | Timestamp with timezone | YYYY-MM-DD HH:MM:SS+TZ |
| INTERVAL | Time span | '1 day 2 hours' |

**Syntax Example:**
```sql
CREATE TABLE datetime_example (
    birth_date DATE,
    event_time TIME,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ,
    duration INTERVAL
);

-- Interval literals
SELECT '1 year 2 months 3 days'::INTERVAL;
SELECT INTERVAL '1 day 2:30:00';
```

## Boolean Type

| Type | Values | Storage |
|------|--------|---------|
| BOOLEAN | TRUE, FALSE, NULL | 1 byte |

**Valid Literal Values:**
- TRUE: `TRUE`, `'t'`, `'true'`, `'y'`, `'yes'`, `'1'`, `'on'`
- FALSE: `FALSE`, `'f'`, `'false'`, `'n'`, `'no'`, `'0'`, `'off'`

**Syntax Example:**
```sql
CREATE TABLE bool_example (
    is_active BOOLEAN DEFAULT TRUE,
    is_deleted BOOLEAN DEFAULT FALSE
);
```

## Binary Types

| Type | Description | Max Size |
|------|-------------|----------|
| BYTEA | Binary data | ~1GB |

**Syntax Example:**
```sql
CREATE TABLE binary_example (
    file_data BYTEA,
    hash BYTEA
);

-- Insert binary (hex format)
INSERT INTO binary_example (hash) VALUES (E'\\xDEADBEEF');
```

## JSON Types

| Type | Description | Operations |
|------|-------------|------------|
| JSON | Text storage, must parse each time | Read-heavy |
| JSONB | Binary storage, parsed once | Write-heavy, indexing |

**Key Functions:**
- `json_extract_path(json, 'key')` - Extract value
- `jsonb_extract_path_text(jsonb, 'key')` - Extract as text
- `json_build_object(key, val, ...)` - Build JSON
- `json_array_elements(json)` - Expand array

**Syntax Example:**
```sql
CREATE TABLE json_example (
    data JSON,
    metadata JSONB
);

-- Query JSON
SELECT data->>'name' FROM json_example;
SELECT metadata->'config'->'value' FROM json_example;

-- Build JSON
SELECT json_build_object('id', 1, 'name', 'test');
```

## UUID Type

| Type | Description |
|------|-------------|
| UUID | 128-bit unique identifier |

**Generation Functions:**
- `gen_random_uuid()` - Random UUID (v4)
- `uuid_generate_v1()` - Time-based UUID (v1)
- `uuid_generate_v4()` - Random UUID (v4)

**Syntax Example:**
```sql
CREATE TABLE uuid_example (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid()
);
```

## Network Address Types

| Type | Description | Example |
|------|-------------|---------|
| INET | IPv4 or IPv6 host | '192.168.1.1' |
| CIDR | IPv4 or IPv6 network | '192.168.1.0/24' |
| MACADDR | MAC address | '08:00:2b:01:02:03' |

**Syntax Example:**
```sql
CREATE TABLE network_example (
    ip_address INET,
    network CIDR,
    mac MACADDR
);
```

## Array Types

| Type | Description |
|------|-------------|
| type[] | Array of any scalar type |

**Syntax Example:**
```sql
CREATE TABLE array_example (
    int_array INTEGER[],
    text_array TEXT[],
    two_dim INTEGER[][]  -- Multi-dimensional
);

-- Insert arrays
INSERT INTO array_example VALUES (
    ARRAY[1, 2, 3],
    ARRAY['a', 'b', 'c'],
    ARRAY[ARRAY[1,2], ARRAY[3,4]]
);

-- Access elements
SELECT int_array[1] FROM array_example;  -- 1-based index
SELECT array_length(int_array, 1) FROM array_example;
```

## Range Types

| Type | Description |
|------|-------------|
| int4range | Range of integers |
| int8range | Range of bigints |
| numrange | Range of numerics |
| tsrange | Range of timestamps |
| tstzrange | Range of timestamptz |
| daterange | Range of dates |

**Syntax Example:**
```sql
CREATE TABLE range_example (
    int_range int4range,
    date_range daterange,
    time_range tsrange
);

-- Insert ranges
INSERT INTO range_example VALUES (
    '[1, 5]',           -- Includes 1, excludes 5
    '[2024-01-01, 2024-12-31]',
    '[2024-01-01 09:00, 2024-01-01 17:00]'
);
```

## Geometric Types

| Type | Description | Representation |
|------|-------------|----------------|
| POINT | 2D point | '(x,y)' |
| LINE | Infinite line | '{A,B,C}' |
| LSEG | Line segment | '((x1,y1),(x2,y2))' |
| BOX | Rectangle | '((x1,y1),(x2,y2))' |
| PATH | Geometric path | '((x1,y1),...)' |
| POLYGON | Closed path | '((x1,y1),...)' |
| CIRCLE | Circle | '<(x,y),r>' |

**Syntax Example:**
```sql
CREATE TABLE geo_example (
    location POINT,
    area POLYGON
);

INSERT INTO geo_example VALUES (
    '(10.5, 20.3)',
    '((0,0), (10,0), (10,10), (0,10))'
);
```

## Text Search Types

| Type | Description |
|------|-------------|
| TSVECTOR | Document representation |
| TSQUERY | Query representation |

**Syntax Example:**
```sql
CREATE TABLE search_example (
    content TEXT,
    search_vector TSVECTOR
);

-- Generate tsvector
UPDATE search_example 
SET search_vector = to_tsvector('english', content);

-- Search
SELECT * FROM search_example 
WHERE search_vector @@ to_tsquery('english', 'search & term');
```

## Column-Store Supported Types

GaussDB column-store tables support limited types:

| Supported | Not Supported |
|-----------|---------------|
| INTEGER, BIGINT, SMALLINT | ARRAY types |
| DECIMAL, NUMERIC | JSON/JSONB |
| CHAR, VARCHAR, TEXT | Composite types |
| DATE, TIME, TIMESTAMP | Range types |
| BOOLEAN | Geometric types |
| BYTEA | Network types (limited) |

## Type Conversion

### CAST Syntax
```sql
CAST(expression AS target_type)
expression::target_type
```

### Common Conversions
```sql
-- String to number
SELECT CAST('123' AS INTEGER);
SELECT '123'::INTEGER;

-- Number to string
SELECT CAST(123 AS VARCHAR);
SELECT 123::TEXT;

-- Date conversions
SELECT CAST('2024-01-01' AS DATE);
SELECT '2024-01-15 10:30:00'::TIMESTAMP;
```

### Implicit Conversion Rules
1. Numeric types: SMALLINT → INTEGER → BIGINT → DECIMAL → REAL → DOUBLE
2. Character types: CHAR → VARCHAR → TEXT
3. Date/Time: DATE → TIMESTAMP (with time 00:00:00)

## Common Validation Issues

| Issue | Example | Solution |
|-------|---------|----------|
| Wrong type name | VARCHAR2(100) | Use VARCHAR(100) |
| Missing precision | DECIMAL | Specify DECIMAL(p,s) |
| Invalid array syntax | {1,2,3} | Use ARRAY[1,2,3] |
| JSON not parsed | '{"a":1}' | Use JSON functions |

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\docs-master-docs\docs-master-docs\docs\en\sql_reference\`
- numeric_types.md
- character_types.md
- date_time_types.md
- boolean_types.md
- binary_types.md
- json_jsonb_types.md
- uuid.md
- network_address_types.md
- array_functions_and_operators.md
- range_type.md