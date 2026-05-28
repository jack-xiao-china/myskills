---
name: functions-operators
description: MySQL 8.4 Functions and Operators - arithmetic, comparison, logical, string, date, JSON, aggregate, window
type: reference
---

# MySQL 8.4 Functions and Operators Reference

## Table of Contents
- [14.1 Operators](#14-1-operators)
- [14.2 Operator Precedence](#14-2-operator-precedence)
- [14.3 Type Conversion](#14-3-type-conversion)
- [14.4 Comparison Functions](#14-4-comparison-functions)
- [14.5 Control Flow Functions](#14-5-control-flow-functions)
- [14.6 Numeric Functions](#14-6-numeric-functions)
- [14.7 Date/Time Functions](#14-7-date-time-functions)
- [14.8 String Functions](#14-8-string-functions)
- [14.9 Aggregate Functions](#14-9-aggregate-functions)
- [14.10 Window Functions](#14-10-window-functions)
- [14.11 JSON Functions](#14-11-json-functions)
- [14.12 Cast Functions](#14-12-cast-functions)
- [14.13 Bit Functions](#14-13-bit-functions)
- [14.14 Locking Functions](#14-14-locking-functions)

---

## 14.1 Operators

### Arithmetic Operators

| Operator | Description | Example |
|----------|-------------|---------|
| + | Addition | 1 + 2 = 3 |
| - | Subtraction | 5 - 3 = 2 |
| * | Multiplication | 2 * 3 = 6 |
| / | Division (floating point) | 7 / 2 = 3.5 |
| DIV | Integer division | 7 DIV 2 = 3 |
| %, MOD | Modulo | 7 % 3 = 1 |

**NULL behavior:** Any arithmetic with NULL returns NULL

**Constraints:**
- Division by zero returns NULL (not error)
- Integer overflow: wrapped to bigint, or float/double overflow returns special values

---

### Comparison Operators

| Operator | Description | Example |
|----------|-------------|---------|
| = | Equal | 1 = 1 → TRUE |
| <=> | NULL-safe equal | NULL <=> NULL → TRUE |
| <> or != | Not equal | 1 != 2 → TRUE |
| < | Less than | 1 < 2 → TRUE |
| > | Greater than | 2 > 1 → TRUE |
| <= | Less or equal | 1 <= 2 → TRUE |
| >= | Greater or equal | 2 >= 1 → TRUE |

**NULL behavior:**
- All comparisons with NULL return NULL (unknown), except `<=>`
- `<=>`: returns TRUE if both NULL, FALSE if one NULL

---

### Logical Operators

| Operator | Description | Example |
|----------|-------------|---------|
| AND, && | Logical AND | TRUE AND TRUE → TRUE |
| OR, || | Logical OR | TRUE OR FALSE → TRUE |
| NOT, ! | Logical NOT | NOT TRUE → FALSE |
| XOR | Exclusive OR | TRUE XOR TRUE → FALSE |

**NULL behavior:**
- NULL AND TRUE → NULL
- NULL AND FALSE → FALSE
- NULL OR TRUE → TRUE
- NULL OR FALSE → NULL
- NOT NULL → NULL

---

### Bitwise Operators

| Operator | Description | Example |
|----------|-------------|---------|
| & | Bitwise AND | 5 & 3 = 1 (0b101 & 0b011) |
| \| | Bitwise OR | 5 \| 3 = 7 |
| ^ | Bitwise XOR | 5 ^ 3 = 6 |
| ~ | Bitwise NOT | ~0 = -1 (64-bit signed) |
| << | Left shift | 1 << 2 = 4 |
| >> | Right shift | 4 >> 1 = 2 |

**Constraints:**
- Operands converted to BIGINT (64-bit signed)
- Result is BIGINT
- Shift with negative bits: undefined behavior

---

## 14.2 Operator Precedence

**Precedence (highest to lowest):**
1. `BINARY, COLLATE`
2. `!` (NOT)
3. `-` (unary minus), `~` (bitwise NOT)
4. `^` (XOR)
5. `*`, `/`, `DIV`, `%`, `MOD`
6. `+`, `-` (binary)
7. `<<`, `>>`
8. `&`
9. `|`
10. `=`, `<=>`, `>=`, `>`, `<=`, `<`, `<>`, `!=`
11. `IS`, `LIKE`, `REGEXP`, `IN`
12. `BETWEEN`
13. `AND`
14. `XOR`
15. `OR`
16. `:=` (assignment)

**Override precedence with parentheses**

---

## 14.3 Type Conversion

### Implicit Conversion Rules

**Numeric context:**
- Strings converted to numbers
- Leading numeric portion used
- Non-numeric string → 0

**String context:**
- Numbers converted to strings
- Determined by connection character set

**Comparison rules:**
- Compare numbers numerically if both operands numeric
- Compare strings lexically if both operands strings
- Mixed: convert string to number

### CAST and CONVERT Functions

```sql
CAST(expr AS type)
CONVERT(expr, type)
CONVERT(expr USING charset)
```

**Types:**
- BINARY[(N)]
- CHAR[(N)] [CHARACTER SET charset]
- DATE, DATETIME, TIME
- DECIMAL[(M[,D])]
- SIGNED [INTEGER]
- UNSIGNED [INTEGER]
- JSON (MySQL 8.0+)
- DOUBLE
- FLOAT
- YEAR

---

## 14.4 Comparison Functions

### BETWEEN

```sql
expr BETWEEN min AND max
expr NOT BETWEEN min AND max
```
- Equivalent to: `expr >= min AND expr <= max`
- NULL handling: if any operand NULL, result NULL

### IN

```sql
expr IN (value1, value2, ...)
expr IN (subquery)
expr NOT IN (value_list)
```
- NULL handling: if expr NULL → NULL
- If any value in list NULL and expr not matched → NULL
- Subquery: returns TRUE if expr matches any row

### LIKE

```sql
expr LIKE pattern [ESCAPE escape_char]
expr NOT LIKE pattern
```

**Wildcards:**
- `%`: matches any sequence of characters (including empty)
- `_`: matches any single character

**Escape character:**
- Default: `\`
- Specify custom: `LIKE '100%' ESCAPE '#'` (# as escape)

**Case sensitivity:** depends on collation (ci = insensitive, bin = sensitive)

### REGEXP / RLIKE

```sql
expr REGEXP pattern
expr RLIKE pattern
expr NOT REGEXP pattern
```
- Uses POSIX regular expressions
- Returns 1 if matches, 0 if not, NULL if any operand NULL

### IS NULL / IS NOT NULL

```sql
expr IS NULL
expr IS NOT NULL
expr ISNULL(expr)  -- Function form
```
- Proper way to check for NULL (not `expr = NULL`)
- ISNULL(expr) returns 1 if NULL, 0 otherwise

### COALESCE

```sql
COALESCE(expr1, expr2, ...)
```
- Returns first non-NULL expression
- Returns NULL if all NULL

### NULLIF

```sql
NULLIF(expr1, expr2)
```
- Returns NULL if expr1 = expr2
- Returns expr1 otherwise

---

## 14.5 Control Flow Functions

### IF

```sql
IF(cond, true_val, false_val)
```
- Returns true_val if cond is TRUE
- Returns false_val if cond is FALSE or NULL

### IFNULL

```sql
IFNULL(expr1, expr2)
```
- Returns expr1 if not NULL
- Returns expr2 if expr1 is NULL

### CASE

```sql
-- Simple CASE
CASE expr
    WHEN val1 THEN result1
    WHEN val2 THEN result2
    ELSE default_result
END

-- Searched CASE
CASE
    WHEN cond1 THEN result1
    WHEN cond2 THEN result2
    ELSE default_result
END
```
- Returns first matching result
- ELSE returns NULL if omitted and no match

---

## 14.6 Numeric Functions

### Mathematical Functions

| Function | Description | Example |
|----------|-------------|---------|
| ABS(x) | Absolute value | ABS(-5) = 5 |
| CEIL(x), CEILING(x) | Round up | CEIL(3.2) = 4 |
| FLOOR(x) | Round down | FLOOR(3.8) = 3 |
| ROUND(x, d) | Round to d decimals | ROUND(3.456, 2) = 3.46 |
| TRUNCATE(x, d) | Truncate to d decimals | TRUNCATE(3.456, 2) = 3.45 |
| SIGN(x) | Sign (-1, 0, 1) | SIGN(-5) = -1 |
| SQRT(x) | Square root | SQRT(4) = 2 |
| POWER(x, y), POW | Power | POWER(2, 3) = 8 |
| EXP(x) | e^x | EXP(1) = 2.718... |
| LN(x), LOG(x) | Natural log | LN(2.718) ≈ 1 |
| LOG10(x) | Base-10 log | LOG10(100) = 2 |
| LOG2(x) | Base-2 log | LOG2(8) = 3 |
| PI() | π constant | PI() = 3.14159... |
| MOD(x, y) | Modulo | MOD(7, 3) = 1 |
| RAND([seed]) | Random 0-1 | RAND() |
| SIN, COS, TAN, etc. | Trigonometric | SIN(PI()) = 0 |

**NULL handling:** All return NULL if input is NULL

---

## 14.7 Date/Time Functions

### Current Date/Time

| Function | Description |
|----------|-------------|
| NOW() | Current datetime (query start) |
| CURRENT_TIMESTAMP() | Alias for NOW() |
| LOCALTIME(), LOCALTIMESTAMP() | Alias for NOW() |
| SYSDATE() | Current datetime (at execution) |
| CURRENT_DATE(), CURDATE() | Current date |
| CURRENT_TIME(), CURTIME() | Current time |
| UNIX_TIMESTAMP() | Seconds since epoch |
| UTC_DATE(), UTC_TIME(), UTC_TIMESTAMP() | UTC versions |

### Date Arithmetic

| Function | Description |
|----------|-------------|
| DATE_ADD(date, INTERVAL expr unit) | Add interval |
| DATE_SUB(date, INTERVAL expr unit) | Subtract interval |
| ADDDATE(date, days) or ADDDATE(date, INTERVAL) | Add days or interval |
| SUBDATE(date, days) | Subtract days |
| DATEDIFF(date1, date2) | Days difference |
| TIMEDIFF(time1, time2) | Time difference |
| TIMESTAMPDIFF(unit, ts1, ts2) | Timestamp difference in unit |

**Interval units:** SECOND, MINUTE, HOUR, DAY, WEEK, MONTH, QUARTER, YEAR, etc.

### Date Extraction

| Function | Description |
|----------|-------------|
| YEAR(date) | Year (1000-9999) |
| MONTH(date) | Month (1-12) |
| DAY(date), DAYOFMONTH | Day (1-31) |
| HOUR(time) | Hour (0-23) |
| MINUTE(time) | Minute (0-59) |
| SECOND(time) | Second (0-59) |
| WEEK(date, mode) | Week number |
| QUARTER(date) | Quarter (1-4) |
| DAYOFWEEK(date) | Weekday (1=Sunday) |
| DAYOFYEAR(date) | Day of year (1-366) |
| LAST_DAY(date) | Last day of month |
| EXTRACT(unit FROM date) | Extract part |

### Date Formatting

| Function | Description |
|----------|-------------|
| DATE_FORMAT(date, format) | Format date |
| TIME_FORMAT(time, format) | Format time |
| STR_TO_DATE(str, format) | Parse date string |

**Format specifiers:**
- `%Y`: 4-digit year
- `%y`: 2-digit year
- `%m`: month (01-12)
- `%d`: day (01-31)
- `%H`: hour (00-23)
- `%i`: minute (00-59)
- `%s`: second (00-59)

---

## 14.8 String Functions

### String Length

| Function | Description |
|----------|-------------|
| LENGTH(str) | Length in bytes |
| CHAR_LENGTH(str) | Length in characters |
| BIT_LENGTH(str) | Length in bits |
| OCTET_LENGTH(str) | Alias for LENGTH |

### String Manipulation

| Function | Description |
|----------|-------------|
| CONCAT(str1, str2, ...) | Concatenate strings |
| CONCAT_WS(sep, str1, ...) | Concatenate with separator |
| SUBSTRING(str, pos, len) | Extract substring |
| MID(str, pos, len) | Alias for SUBSTRING |
| LEFT(str, len) | Left len characters |
| RIGHT(str, len) | Right len characters |
| REPLACE(str, from, to) | Replace occurrences |
| INSERT(str, pos, len, new) | Insert at position |
| LPAD(str, len, pad) | Left pad |
| RPAD(str, len, pad) | Right pad |
| TRIM(str), LTRIM, RTRIM | Remove spaces |
| REVERSE(str) | Reverse string |
| REPEAT(str, count) | Repeat string |
| SPACE(n) | n spaces |

### String Search

| Function | Description |
|----------|-------------|
| INSTR(str, substr) | Position of substring |
| LOCATE(substr, str), LOCATE(substr, str, pos) | Position |
| POSITION(substr IN str) | Alias for LOCATE |
| FIND_IN_SET(str, strlist) | Position in SET-like string |
| ELT(N, str1, str2, ...) | Return N-th string |
| FIELD(str, str1, str2, ...) | Position of str in list |

### Case Conversion

| Function | Description |
|----------|-------------|
| UPPER(str), UCASE | Upper case |
| LOWER(str), LCASE | Lower case |
| LCASE depends on character set collation |

### Other

| Function | Description |
|----------|-------------|
| QUOTE(str) | Quote string for SQL |
| HEX(str), UNHEX | Hex conversion |
| ASCII(str) | ASCII code of first char |
| ORD(str) | Multi-byte character code |
| CONV(num, from_base, to_base) | Base conversion |
| FORMAT(num, decimals) | Format number |
| STRCMP(str1, str2) | Compare strings (-1, 0, 1) |

---

## 14.9 Aggregate Functions

### Basic Aggregates

| Function | Description |
|----------|-------------|
| COUNT(*) | Count all rows |
| COUNT(expr) | Count non-NULL expr values |
| COUNT(DISTINCT expr) | Count distinct values |
| SUM(expr) | Sum values |
| AVG(expr) | Average |
| MIN(expr) | Minimum |
| MAX(expr) | Maximum |
| GROUP_CONCAT(expr) | Concatenate values |

**NULL handling:** Aggregate functions ignore NULL values (except COUNT(*))

### GROUP_CONCAT

```sql
GROUP_CONCAT([DISTINCT] expr [ORDER BY ...] [SEPARATOR sep])
```
- Maximum length: `group_concat_max_len` system variable (default 1024)
- Example: `GROUP_CONCAT(name ORDER BY name SEPARATOR ', ')`

---

## 14.10 Window Functions

### Ranking Functions

| Function | Description |
|----------|-------------|
| ROW_NUMBER() | Sequential row number |
| RANK() | Rank with gaps for ties |
| DENSE_RANK() | Rank without gaps |
| CUME_DIST() | Cumulative distribution |
| PERCENT_RANK() | Percentile rank |

### Value Functions

| Function | Description |
|----------|-------------|
| FIRST_VALUE(expr) | First value in window |
| LAST_VALUE(expr) | Last value in window |
| NTH_VALUE(expr, n) | N-th value |
| LEAD(expr, offset) | Value from following row |
| LAG(expr, offset) | Value from preceding row |

### Aggregate Window Functions

COUNT, SUM, AVG, MIN, MAX can be used as window functions

### Window Syntax

```sql
function_name(...) OVER (
    [PARTITION BY expr_list]
    [ORDER BY order_list]
    [frame_clause]
)

-- Frame clause
ROWS BETWEEN start AND end
-- start/end: UNBOUNDED PRECEDING, CURRENT ROW, n PRECEDING, n FOLLOWING, UNBOUNDED FOLLOWING
```

---

## 14.11 JSON Functions

### Creation

| Function | Description |
|----------|-------------|
| JSON_ARRAY(val1, ...) | Create JSON array |
| JSON_OBJECT(key1, val1, ...) | Create JSON object |
| JSON_QUOTE(str) | Quote string as JSON value |

### Extraction

| Function | Description |
|----------|-------------|
| JSON_EXTRACT(doc, path) | Extract value |
| JSON_UNQUOTE(doc) | Unquote JSON string |
| doc->path | Alias for JSON_EXTRACT |
| doc->>path | Alias for JSON_EXTRACT + JSON_UNQUOTE |

### Search

| Function | Description |
|----------|-------------|
| JSON_CONTAINS(doc, val) | Check if contains |
| JSON_CONTAINS_PATH(doc, one/all, path) | Check if path exists |
| JSON_SEARCH(doc, one/all, str) | Search for string |

### Modification

| Function | Description |
|----------|-------------|
| JSON_SET(doc, path, val) | Set or insert value |
| JSON_INSERT(doc, path, val) | Insert if not exists |
| JSON_REPLACE(doc, path, val) | Replace existing |
| JSON_REMOVE(doc, path) | Remove element |
| JSON_MERGE(doc1, doc2) | Merge documents |
| JSON_MERGE_PRESERVE | Merge preserving duplicates |

### Utility

| Function | Description |
|----------|-------------|
| JSON_TYPE(val) | Type of JSON value |
| JSON_VALID(val) | Check if valid JSON |
| JSON_DEPTH(doc) | Maximum depth |
| JSON_LENGTH(doc) | Number of elements |
| JSON_KEYS(doc) | Keys of object |
| JSON_PRETTY(doc) | Pretty format |

---

## 14.12 Cast Functions

```sql
CAST(expr AS type)
CONVERT(expr, type)
CONVERT(expr USING charset)
BINARY expr  -- Cast to binary string
```

**Constraints:**
- Casting to DATE/DATETIME may fail for invalid formats
- JSON type requires valid JSON input
- DECIMAL: specify precision if needed

---

## 14.13 Bit Functions

| Function | Description |
|----------|-------------|
| BIT_COUNT(n) | Number of set bits |
| BIT_AND(expr), BIT_OR, BIT_XOR | Aggregate bit operations |

---

## 14.14 Locking Functions

### GET_LOCK

```sql
GET_LOCK(lock_name, timeout)
```
- Returns 1 if acquired, 0 if timeout, NULL if error
- lock_name: string (max 64 chars)
- timeout: seconds (negative = infinite)

### RELEASE_LOCK

```sql
RELEASE_LOCK(lock_name)
```
- Returns 1 if released, 0 if not held, NULL if doesn't exist

### IS_USED_LOCK

```sql
IS_USED_LOCK(lock_name)
```
- Returns connection ID holding lock, NULL if free

### IS_FREE_LOCK

```sql
IS_FREE_LOCK(lock_name)
```
- Returns 1 if free, 0 if used, NULL if error

**Constraints:**
- Locks are session-level
- Automatically released on connection close
- Can hold multiple locks simultaneously