---
name: gaussdb-functions
description: GaussDB/openGauss built-in functions and operators reference
type: reference
---

# GaussDB Functions and Operators Reference

## Mathematical Functions

| Function | Description | Example |
|----------|-------------|---------|
| ABS(x) | Absolute value | ABS(-5) → 5 |
| CEIL(x) / CEILING(x) | Round up | CEIL(4.3) → 5 |
| FLOOR(x) | Round down | FLOOR(4.7) → 4 |
| ROUND(x [, d]) | Round to d decimals | ROUND(4.567, 2) → 4.57 |
| TRUNC(x [, d]) | Truncate to d decimals | TRUNC(4.567, 2) → 4.56 |
| SIGN(x) | Sign of number | SIGN(-5) → -1 |
| MOD(x, y) | Remainder | MOD(7, 3) → 1 |
| POWER(x, y) | x^y | POWER(2, 3) → 8 |
| SQRT(x) | Square root | SQRT(16) → 4 |
| EXP(x) | e^x | EXP(1) → 2.718... |
| LN(x) | Natural log | LN(2.718) → 1 |
| LOG(x) / LOG10(x) | Base 10 log | LOG(100) → 2 |
| RANDOM() | Random 0-1 | RANDOM() → 0.123... |
| PI() | Pi constant | PI() → 3.14159... |

## String Functions

### Basic Operations
| Function | Description | Example |
|----------|-------------|---------|
| LENGTH(s) | String length | LENGTH('hello') → 5 |
| CHAR_LENGTH(s) | Character length | CHAR_LENGTH('你好') → 2 |
| LOWER(s) | Lowercase | LOWER('HELLO') → 'hello' |
| UPPER(s) | Uppercase | UPPER('hello') → 'HELLO' |
| INITCAP(s) | Capitalize first | INITCAP('hello world') → 'Hello World' |
| TRIM([BOTH|LEADING|TRAILING] x FROM s) | Remove characters | TRIM('  hello  ') → 'hello' |
| LTRIM(s [, x]) | Remove left | LTRIM('xxhello', 'x') → 'hello' |
| RTRIM(s [, x]) | Remove right | RTRIM('helloxx', 'x') → 'hello' |
| LPAD(s, len, pad) | Left pad | LPAD('hi', 5, 'x') → 'xxxhi' |
| RPAD(s, len, pad) | Right pad | RPAD('hi', 5, 'x') → 'hixxx' |
| REPLACE(s, from, to) | Replace | REPLACE('hello', 'l', 'x') → 'hexxo' |
| SUBSTRING(s FROM start [FOR len]) | Extract | SUBSTRING('hello' FROM 2 FOR 3) → 'ell' |
| SUBSTR(s, start [, len]) | Extract | SUBSTR('hello', 2, 3) → 'ell' |
| LEFT(s, n) | First n chars | LEFT('hello', 3) → 'hel' |
| RIGHT(s, n) | Last n chars | RIGHT('hello', 3) → 'llo' |
| CONCAT(s1, s2, ...) | Concatenate | CONCAT('a', 'b', 'c') → 'abc' |
| CONCAT_WS(sep, s1, s2, ...) | Concat with separator | CONCAT_WS('-', 'a', 'b') → 'a-b' |
| POSITION(sub IN s) / STRPOS(s, sub) | Find position | POSITION('ll' IN 'hello') → 3 |
| REVERSE(s) | Reverse | REVERSE('hello') → 'olleh' |
| REPEAT(s, n) | Repeat n times | REPEAT('ab', 3) → 'ababab' |
| SPLIT_PART(s, delim, n) | Split and get nth | SPLIT_PART('a,b,c', ',', 2) → 'b' |

### Pattern Matching
| Operator/Function | Description | Example |
|-------------------|-------------|---------|
| LIKE | Simple pattern | 'hello' LIKE 'h%' → true |
| ILIKE | Case-insensitive LIKE | 'Hello' ILIKE 'h%' → true |
| SIMILAR TO | SQL regex | 'hello' SIMILAR TO 'h[a-z]+' → true |
| POSIX Operators | ~, ~*, !~, !~* | 'hello' ~ '^h.*o$' → true |
| REGEXP_REPLACE | Regex replace | REGEXP_REPLACE('hello', 'l+', 'x') → 'hexo' |
| REGEXP_MATCHES | Regex matches | REGEXP_MATCHES('hello', '[a-z]', 'g') → {h,e,l,l,o} |
| REGEXP_SPLIT_TO_ARRAY | Regex split | REGEXP_SPLIT_TO_ARRAY('hello', 'l') → {he,o} |
| REGEXP_SPLIT_TO_TABLE | Regex split to rows | See documentation |

## Date/Time Functions

### Current Date/Time
| Function | Description |
|----------|-------------|
| CURRENT_DATE | Current date |
| CURRENT_TIME | Current time with timezone |
| CURRENT_TIMESTAMP / NOW() | Current timestamp |
| LOCALTIME | Current time without timezone |
| LOCALTIMESTAMP | Current timestamp without timezone |

### Extraction
| Function | Description | Example |
|----------|-------------|---------|
| EXTRACT(field FROM timestamp) | Extract component | EXTRACT(YEAR FROM '2024-05-15') → 2024 |
| DATE_PART(field, timestamp) | Extract as number | DATE_PART('month', timestamp) → 5 |
| YEAR(timestamp) | Year | YEAR('2024-05-15') → 2024 |
| MONTH(timestamp) | Month | MONTH('2024-05-15') → 5 |
| DAY(timestamp) | Day | DAY('2024-05-15') → 15 |
| HOUR(timestamp) | Hour | HOUR('10:30:00') → 10 |

### Date Arithmetic
| Function | Description | Example |
|----------|-------------|---------|
| AGE(timestamp1, timestamp2) | Interval between | AGE('2024-05-15', '2024-01-01') → '4 mons 14 days' |
| DATE_TRUNC(field, timestamp) | Truncate to precision | DATE_TRUNC('month', '2024-05-15') → '2024-05-01' |
| DATE_ADD(interval, timestamp) | Add interval | DATE_ADD('1 day', '2024-05-15') → '2024-05-16' |
| DATE_SUB(timestamp, interval) | Subtract interval | DATE_SUB('2024-05-15', '1 day') → '2024-05-14' |
| + interval | Add interval | '2024-05-15'::date + '1 day'::interval |
| - interval | Subtract | '2024-05-15'::date - '1 day'::interval |

### Formatting
| Function | Description | Example |
|----------|-------------|---------|
| TO_CHAR(timestamp, format) | Format to string | TO_CHAR(NOW(), 'YYYY-MM-DD HH24:MI:SS') |
| TO_DATE(string, format) | Parse date | TO_DATE('2024-05-15', 'YYYY-MM-DD') |
| TO_TIMESTAMP(string, format) | Parse timestamp | TO_TIMESTAMP('2024-05-15 10:30', 'YYYY-MM-DD HH24:MI') |

**Format Patterns:**
- YYYY: 4-digit year, YY: 2-digit year
- MM: month (01-12), Month: month name
- DD: day (01-31)
- HH24: hour (00-23), HH12: hour (01-12)
- MI: minute, SS: second
- MS: milliseconds, US: microseconds

## JSON Functions

### Extraction
| Function | Description | Example |
|----------|-------------|---------|
| json -> key | Get JSON object field | data -> 'name' |
| json ->> key | Get as text | data ->> 'name' → 'John' |
| json -> n | Get array element | data -> 0 |
| json ->> n | Get array element as text | data ->> 0 |
| json_extract_path(json, keys...) | Extract path | json_extract_path(data, 'user', 'name') |
| json_extract_path_text(json, keys...) | Extract path as text | json_extract_path_text(data, 'user', 'name') |

### Construction
| Function | Description | Example |
|----------|-------------|---------|
| json_build_object(key, val, ...) | Build object | json_build_object('id', 1, 'name', 'test') |
| json_build_array(val, ...) | Build array | json_build_array(1, 2, 3) |
| json_object(keys, values) | Build from arrays | json_object(ARRAY['a','b'], ARRAY[1,2]) |
| json_agg(expression) | Aggregate to array | json_agg(row) |
| json_object_agg(key, value) | Aggregate to object | json_object_agg(name, value) |

### Processing
| Function | Description | Example |
|----------|-------------|---------|
| json_array_elements(json) | Expand array to rows | json_array_elements('[1,2,3]') → 1, 2, 3 |
| json_each(json) | Expand object to rows | json_each('{"a":1,"b":2}') → (a,1), (b,2) |
| json_typeof(json) | Get type | json_typeof('"hello"') → 'string' |
| json_strip_nulls(json) | Remove nulls | json_strip_nulls('{"a":1,"b":null}') → '{"a":1}' |

### JSONB Specific
| Operator | Description | Example |
|----------|-------------|---------|
| jsonb @> jsonb | Contains | '{"a":1}' @> '{"a":1}' → true |
| jsonb <@ jsonb | Contained by | '{"a":1}' <@ '{"a":1,"b":2}' → true |
| jsonb ? key | Key exists | '{"a":1}' ? 'a' → true |
| jsonb ?| array | Any key exists | '{"a":1}' ?| ARRAY['a','b'] → true |
| jsonb ?& array | All keys exist | '{"a":1,"b":2}' ?& ARRAY['a','b'] → true |
| jsonb || jsonb | Merge | '{"a":1}' || '{"b":2}' → '{"a":1,"b":2}' |
| jsonb - key | Remove key | '{"a":1,"b":2}' - 'b' → '{"a":1}' |
| jsonb #- path | Remove at path | '{"a":{"b":1}}' #- '{a,b}' → '{"a":{}}' |

## Array Functions

### Construction
| Function | Description | Example |
|----------|-------------|---------|
| ARRAY[val, ...] | Build array | ARRAY[1, 2, 3] |
| array_agg(expression) | Aggregate to array | array_agg(id) |
| ARRAY_FILL(val, dims) | Fill with value | ARRAY_FILL(0, ARRAY[3]) → {0,0,0} |

### Access
| Operator/Function | Description | Example |
|-------------------|-------------|---------|
| array[n] | Access element (1-based) | ARRAY[1,2,3][1] → 1 |
| array_length(array, dim) | Length of dimension | array_length(ARRAY[1,2,3], 1) → 3 |
| cardinality(array) | Total elements | cardinality(ARRAY[[1,2],[3,4]]) → 4 |
| array_dims(array) | Dimensions text | array_dims(ARRAY[[1,2],[3,4]]) → '[1:2][1:2]' |

### Operations
| Function | Description | Example |
|----------|-------------|---------|
| array_append(array, val) | Append | array_append(ARRAY[1,2], 3) → {1,2,3} |
| array_prepend(val, array) | Prepend | array_prepend(0, ARRAY[1,2]) → {0,1,2} |
| array_cat(a1, a2) | Concatenate | array_cat(ARRAY[1,2], ARRAY[3,4]) → {1,2,3,4} |
| array_remove(array, val) | Remove all | array_remove(ARRAY[1,2,1], 1) → {2} |
| array_replace(array, old, new) | Replace | array_replace(ARRAY[1,2,1], 1, 0) → {0,2,0} |
| array_position(array, val [, start]) | Find position | array_position(ARRAY[1,2,3], 2) → 2 |
| array_positions(array, val) | All positions | array_positions(ARRAY[1,2,1], 1) → {1,3} |

### Search
| Operator | Description | Example |
|----------|-------------|---------|
| array = array | Equality | ARRAY[1,2] = ARRAY[1,2] → true |
| array @> array | Contains | ARRAY[1,2,3] @> ARRAY[1,2] → true |
| array <@ array | Contained by | ARRAY[1,2] <@ ARRAY[1,2,3] → true |
| val IN array | Element in array | 2 IN ARRAY[1,2,3] → true |

### Expansion
| Function | Description | Example |
|----------|-------------|---------|
| unnest(array) | Expand to rows | unnest(ARRAY[1,2,3]) → 1, 2, 3 |
| array_to_string(array, delim [, null_str]) | Join | array_to_string(ARRAY[1,2,3], ',') → '1,2,3' |
| string_to_array(string, delim [, null_str]) | Split | string_to_array('a,b,c', ',') → {a,b,c} |

## Aggregate Functions

### Basic Aggregates
| Function | Description | Example |
|----------|-------------|---------|
| COUNT(*) | Count rows | COUNT(*) → 100 |
| COUNT(expression) | Count non-null | COUNT(email) → 95 |
| COUNT(DISTINCT expression) | Count distinct | COUNT(DISTINCT status) → 5 |
| SUM(expression) | Sum | SUM(amount) → 1234.56 |
| AVG(expression) | Average | AVG(price) → 45.67 |
| MIN(expression) | Minimum | MIN(created_at) → '2024-01-01' |
| MAX(expression) | Maximum | MAX(created_at) → '2024-12-31' |

### Statistical Aggregates
| Function | Description |
|----------|-------------|
| STDDEV(expression) | Standard deviation |
| STDDEV_POP(expression) | Population stddev |
| STDDEV_SAMP(expression) | Sample stddev |
| VARIANCE(expression) | Variance |
| VAR_POP(expression) | Population variance |
| VAR_SAMP(expression) | Sample variance |

### Ordered Set Aggregates
| Function | Description | Example |
|----------|-------------|---------|
| PERCENTILE_CONT(fraction) WITHIN GROUP (ORDER BY col) | Continuous percentile | PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) |
| PERCENTILE_DISC(fraction) WITHIN GROUP (ORDER BY col) | Discrete percentile | PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY salary) |
| MODE() WITHIN GROUP (ORDER BY col) | Most frequent value | MODE() WITHIN GROUP (ORDER BY status) |

## Window Functions

### Ranking
| Function | Description |
|----------|-------------|
| ROW_NUMBER() | Sequential number (1, 2, 3...) |
| RANK() | Rank with gaps for ties |
| DENSE_RANK() | Rank without gaps |
| PERCENT_RANK() | Relative rank (0-1) |
| CUME_DIST() | Cumulative distribution |

### Values
| Function | Description |
|----------|-------------|
| FIRST_VALUE(col) | First value in window |
| LAST_VALUE(col) | Last value in window |
| NTH_VALUE(col, n) | Nth value in window |
| LEAD(col [, offset [, default]]) | Next row value |
| LAG(col [, offset [, default]]) | Previous row value |

### Window Syntax
```sql
function_name() OVER (
    [ PARTITION BY expression [, ... ] ]
    [ ORDER BY expression [ ASC | DESC ] [ NULLS { FIRST | LAST } ] [, ... ] ]
    [ frame_clause ]
)

-- Frame clause
{ ROWS | RANGE } frame_start [ frame_end ]
-- frame_start/frame_end:
UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW | n FOLLOWING | UNBOUNDED FOLLOWING
```

**Example:**
```sql
SELECT 
    id,
    amount,
    SUM(amount) OVER (PARTITION BY user_id ORDER BY created_at) as running_total,
    AVG(amount) OVER (PARTITION BY user_id ROWS BETWEEN 3 PRECEDING AND CURRENT ROW) as moving_avg,
    ROW_NUMBER() OVER (ORDER BY amount DESC) as rank
FROM orders;
```

## Conditional Functions

| Function | Description | Example |
|----------|-------------|---------|
| CASE WHEN cond THEN result [ELSE result] END | Conditional | CASE WHEN x > 0 THEN 'positive' ELSE 'negative' END |
| COALESCE(val1, val2, ...) | First non-null | COALESCE(email, phone, 'N/A') |
| NULLIF(val1, val2) | NULL if equal | NULLIF(a, b) |
| GREATEST(val1, val2, ...) | Maximum | GREATEST(1, 5, 3) → 5 |
| LEAST(val1, val2, ...) | Minimum | LEAST(1, 5, 3) → 1 |
| IF(cond, true_val, false_val) | Simple if (MySQL compatible) | IF(x > 0, 'yes', 'no') |
| IFF(cond, true_val, false_val) | Same as IF | IFF(x > 0, 'yes', 'no') |

## Type Conversion Functions

| Function | Description | Example |
|----------|-------------|---------|
| CAST(x AS type) | Standard cast | CAST('123' AS INTEGER) |
| x::type | PostgreSQL-style cast | '123'::INTEGER |
| TO_NUMBER(s, format) | String to number | TO_NUMBER('123.45', '999.99') |
| TO_DATE(s, format) | String to date | TO_DATE('2024-05-15', 'YYYY-MM-DD') |
| TO_TIMESTAMP(s, format) | String to timestamp | TO_TIMESTAMP('2024-05-15 10:30', 'YYYY-MM-DD HH24:MI') |

## System Information Functions

| Function | Description | Example |
|----------|-------------|---------|
| CURRENT_USER | Current user name | CURRENT_USER → 'admin' |
| CURRENT_SCHEMA() | Current schema | CURRENT_SCHEMA() → 'public' |
| CURRENT_DATABASE() | Current database | CURRENT_DATABASE() → 'mydb' |
| VERSION() | Database version | VERSION() → 'PostgreSQL 13.x...' |
| PG_BACKEND_PID() | Process ID | PG_BACKEND_PID() → 12345 |
| PG_POSTMASTER_START_TIME() | Server start time | PG_POSTMASTER_START_TIME() → timestamp |

## Common Validation Issues

| Issue | Example | Fix |
|-------|---------|-----|
| Wrong function name | DATEDIFF() | Use GaussDB equivalent |
| Missing quotes | TO_CHAR(NOW, ...) | TO_CHAR(NOW(), ...) |
| Wrong array syntax | array[0] | Array index starts at 1 |
| NULL in aggregate | AVG(NULL) | Handle NULL with COALESCE |

## Documentation Reference

Full documentation: `D:\Jack.Xiao\dbtools\docs\docs-master-docs\docs-master-docs\docs\en\sql_reference\`
- mathematical_functions_and_operators.md
- character_processing_functions_and_operators.md
- date_and_time_processing_functions_and_operators.md
- json_jsonb_functions_and_operators.md
- array_functions_and_operators.md
- aggregate_functions.md
- window_functions.md
- conditional_expression_functions.md
- type_conversion_functions.md
- system_information_functions.md