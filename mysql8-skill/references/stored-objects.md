---
name: stored-objects
description: MySQL 8.4 Stored Objects - Procedures, Functions, Triggers, Events
type: reference
---

# MySQL 8.4 Stored Objects Reference

## Table of Contents
- [27.1 Stored Procedures](#27-1-stored-procedures)
- [27.2 Stored Functions](#27-2-stored-functions)
- [27.3 Triggers](#27-3-triggers)
- [27.4 Events](#27-4-events)
- [27.5 Variables and Flow Control](#27-5-variables-and-flow-control)
- [27.6 Cursors](#27-6-cursors)
- [27.7 Error Handling](#27-7-error-handling)
- [27.8 Limitations](#27-8-limitations)

---

## 27.1 Stored Procedures

### CREATE PROCEDURE

```sql
CREATE PROCEDURE proc_name ([parameter_list])
    [characteristics]
    routine_body;
```

**Parameters:**
```sql
[IN | OUT | INOUT] param_name data_type
```
- IN: input only (default)
- OUT: output only (initialized to NULL)
- INOUT: both input and output

**Characteristics:**
```sql
LANGUAGE SQL  -- Default
[NOT] DETERMINISTIC
CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIES SQL DATA
SQL SECURITY {DEFINER | INVOKER}
COMMENT 'description'
```

**Example:**
```sql
CREATE PROCEDURE get_customer_orders(IN cust_id INT)
READS SQL DATA
BEGIN
    SELECT * FROM orders WHERE customer_id = cust_id;
END;
```

### CALL Statement

```sql
CALL proc_name([param1, param2, ...]);
CALL proc_name(@var1, @var2);  -- For OUT parameters
```

**OUT Parameter Retrieval:**
```sql
CALL proc(@result);
SELECT @result;  -- Get output value
```

### ALTER PROCEDURE

```sql
ALTER PROCEDURE proc_name
    [characteristics];
```
- Can only change characteristics, not body

### DROP PROCEDURE

```sql
DROP PROCEDURE [IF EXISTS] proc_name;
```

---

## 27.2 Stored Functions

### CREATE FUNCTION

```sql
CREATE FUNCTION func_name ([param_list])
    RETURNS data_type
    [characteristics]
    routine_body;
```

**Parameters:**
- Only IN parameters (no OUT/INOUT)
- All parameters treated as IN by default

**RETURN Requirement:**
- Must have RETURN statement
- Returns specified type

**Characteristics:**
```sql
[NOT] DETERMINISTIC  -- Required specification
CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIES SQL DATA
SQL SECURITY {DEFINER | INVOKER}
COMMENT 'description'
```

**Example:**
```sql
CREATE FUNCTION calculate_tax(amount DECIMAL(10,2))
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN amount * 0.1;
END;
```

### Function Usage

```sql
SELECT calculate_tax(100.00);
SELECT id, calculate_tax(price) FROM products;
UPDATE orders SET tax = calculate_tax(total);
```

### ALTER FUNCTION

```sql
ALTER FUNCTION func_name
    [characteristics];
```

### DROP FUNCTION

```sql
DROP FUNCTION [IF EXISTS] func_name;
```

### Stored Function vs Built-in Function

- If name conflict: user-defined function takes precedence
- Use with caution: may shadow built-in functions

---

## 27.3 Triggers

### CREATE TRIGGER

```sql
CREATE TRIGGER trigger_name
    {BEFORE | AFTER} {INSERT | UPDATE | DELETE}
    ON tbl_name FOR EACH ROW
    [trigger_order]
    trigger_body;

trigger_order:
    FOLLOWS other_trigger_name
    | PRECEDES other_trigger_name
```

**Trigger Timing:**
- BEFORE: executes before the operation
- AFTER: executes after the operation

**Trigger Events:**
- INSERT: for INSERT and LOAD DATA
- UPDATE: for UPDATE
- DELETE: for DELETE and REPLACE (when deleting existing row)

**OLD and NEW Keywords:**
```sql
-- In INSERT triggers
NEW.col_name  -- New value being inserted

-- In UPDATE triggers
OLD.col_name  -- Value before update
NEW.col_name  -- Value after update

-- In DELETE triggers
OLD.col_name  -- Value before deletion
```

**Constraints:**
- Cannot modify NEW in AFTER trigger (already applied)
- Cannot modify OLD in any trigger
- Cannot read OLD in INSERT trigger (no old value)
- Cannot read NEW in DELETE trigger (no new value)

**Example:**
```sql
CREATE TRIGGER before_insert_check
BEFORE INSERT ON products
FOR EACH ROW
BEGIN
    IF NEW.price < 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Price cannot be negative';
    END IF;
END;
```

### Multiple Triggers

- MySQL 5.7+: multiple triggers for same timing/event
- Order specified with FOLLOWS/PRECEDES

```sql
CREATE TRIGGER trigger1
BEFORE INSERT ON t1 FOR EACH ROW ...

CREATE TRIGGER trigger2
BEFORE INSERT ON t1 FOR EACH ROW
FOLLOWS trigger1 ...  -- Execute after trigger1
```

### DROP TRIGGER

```sql
DROP TRIGGER [IF EXISTS] [schema_name.]trigger_name;
```

### Trigger Limitations

- Cannot use: SELECT returning rows, CALL returning OUT params
- Cannot return result set to client
- Cannot create on: temporary tables, views, system tables
- Maximum triggers per table: not limited but practical considerations

---

## 27.4 Events

### Event Scheduler

**Configuration:**
```sql
-- Enable event scheduler
SET GLOBAL event_scheduler = ON;
-- Check status
SHOW PROCESSLIST;  -- Shows 'event_scheduler' thread
```

### CREATE EVENT

```sql
CREATE EVENT [IF NOT EXISTS] event_name
    ON SCHEDULE schedule
    [ON COMPLETION [NOT] PRESERVE]
    [ENABLE | DISABLE | DISABLE ON SLAVE]
    [COMMENT 'description']
    DO event_body;

schedule:
    AT timestamp [+ INTERVAL interval]
    | EVERY interval [STARTS timestamp] [ENDS timestamp]
```

**One-Time Event:**
```sql
CREATE EVENT cleanup_event
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 HOUR
DO DELETE FROM logs WHERE created_at < NOW() - INTERVAL 30 DAY;
```

**Recurring Event:**
```sql
CREATE EVENT daily_cleanup
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_TIMESTAMP
DO DELETE FROM logs WHERE created_at < NOW() - INTERVAL 30 DAY;
```

### ALTER EVENT

```sql
ALTER EVENT event_name
    [ON SCHEDULE schedule]
    [ON COMPLETION [NOT] PRESERVE]
    [RENAME TO new_name]
    [ENABLE | DISABLE | DISABLE ON SLAVE]
    [COMMENT 'comment']
    [DO event_body];
```

### DROP EVENT

```sql
DROP EVENT [IF EXISTS] event_name;
```

### Event Information

```sql
SHOW EVENTS [FROM schema_name];
SELECT * FROM INFORMATION_SCHEMA.EVENTS;
```

---

## 27.5 Variables and Flow Control

### Local Variables

```sql
DECLARE var_name data_type [DEFAULT value];
SET var_name = value;
SET var_name = (SELECT col FROM t1 WHERE id = 1);
```

**Variable Types:**
- Any MySQL data type
- Default: NULL if not specified
- Scope: BEGIN-END block

### User Variables

```sql
SET @var_name = value;
SELECT @var_name := col FROM t1;  -- Assignment in SELECT
```

- Scope: session level
- Persist across procedure calls

### System Variables

```sql
SET @@global.var_name = value;  -- Global
SET @@session.var_name = value;  -- Session (default)
SET @@var_name = value;  -- Session
```

### IF Statement

```sql
IF condition THEN statements
    [ELSEIF condition THEN statements]
    [ELSE statements]
END IF;
```

### CASE Statement

```sql
-- Simple CASE
CASE case_value
    WHEN when_value THEN statements
    [WHEN when_value THEN statements]
    [ELSE statements]
END CASE;

-- Searched CASE
CASE
    WHEN condition THEN statements
    [WHEN condition THEN statements]
    [ELSE statements]
END CASE;
```

### LOOP Statement

```sql
[label:] LOOP
    statements
    IF condition THEN LEAVE label; END IF;
END LOOP label;
```

### LEAVE Statement

```sql
LEAVE label;  -- Exit labeled block
```

### ITERATE Statement

```sql
ITERATE label;  -- Restart loop iteration
```

### WHILE Statement

```sql
[label:] WHILE condition DO
    statements
END WHILE [label];
```

### REPEAT Statement

```sql
[label:] REPEAT
    statements
UNTIL condition
END REPEAT [label];
```

### FOR Statement (MySQL 8.0+)

```sql
[label:] FOR var_name IN cursor_name DO
    statements
END FOR [label];
```

---

## 27.6 Cursors

### Cursor Declaration

```sql
DECLARE cursor_name CURSOR FOR select_statement;
```

### Cursor Operations

```sql
OPEN cursor_name;  -- Open cursor
FETCH cursor_name INTO var_list;  -- Fetch next row
CLOSE cursor_name;  -- Close cursor
```

### Cursor Handler

```sql
DECLARE CONTINUE HANDLER FOR NOT FOUND
    SET done = TRUE;

-- Usage
OPEN cur1;
read_loop: LOOP
    FETCH cur1 INTO var1, var2;
    IF done THEN LEAVE read_loop; END IF;
    -- Process row
END LOOP;
CLOSE cur1;
```

### Cursor Limitations

- Asensitive: may or may not reflect changes in underlying table
- Read-only: cannot modify through cursor
- Non-scrollable: can only fetch next row, not previous or random

---

## 27.7 Error Handling

### DECLARE HANDLER

```sql
DECLARE handler_action HANDLER
    FOR handler_value [, handler_value] ...
    statement;

handler_action:
    CONTINUE  -- Continue execution after handler
    | EXIT    -- Exit current block
    | UNDO    -- Not supported (reserved for future)

handler_value:
    SQLSTATE value
    | condition_name
    | SQLWARNING (SQLSTATE class '01')
    | NOT FOUND (SQLSTATE class '02')
    | SQLEXCEPTION (all other SQLSTATEs)
    | mysql_error_code
```

**Example:**
```sql
DECLARE CONTINUE HANDLER FOR SQLEXCEPTION
BEGIN
    GET DIAGNOSTICS CONDITION 1 @errno = MYSQL_ERRNO, @text = MESSAGE_TEXT;
    INSERT INTO error_log VALUES (@errno, @text, NOW());
END;
```

### SIGNAL Statement

```sql
SIGNAL SQLSTATE sqlstate_value
    [SET MESSAGE_TEXT = message, MYSQL_ERRNO = errno, ...];
```

**Example:**
```sql
IF NEW.price < 0 THEN
    SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid price value';
END IF;
```

### RESIGNAL Statement

```sql
RESIGNAL;  -- Re-raise current error
RESIGNAL SET MESSAGE_TEXT = 'Modified message';
RESIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'New error';
```

### GET DIAGNOSTICS

```sql
GET DIAGNOSTICS var1 = statement_count, var2 = condition_count;

GET DIAGNOSTICS CONDITION 1
    var1 = MYSQL_ERRNO,
    var2 = MESSAGE_TEXT,
    var3 = RETURNED_SQLSTATE;
```

---

## 27.8 Limitations

### Stored Procedure Limitations

**Cannot use:**
- Prepared statements (PREPARE/EXECUTE) in stored procedures (MySQL 8.0 allows limited)
- LOAD DATA INFILE
- Dynamic SQL with table/column names
- LOCK TABLES (deprecated)

** Restrictions:**
- Maximum recursion depth: `max_sp_recursion_depth`
- No COMMIT/ROLLBACK in triggers

### Stored Function Limitations

**Cannot contain:**
- Statements that modify tables (INSERT/UPDATE/DELETE)
- Statements that use transaction control
- Queries returning result sets
- FLUSH statements
- Prepared statements

**Allowed:**
- SELECT statements (if READS SQL DATA declared)
- SET of local variables
- Control structures
- RETURN statement

### Trigger Limitations

**Cannot:**
- Return result sets
- Use SELECT returning rows
- Use explicit or implicit commit/rollback
- Create on temporary tables
- Use CALL for procedures returning OUT values
- Use dynamic SQL

### Event Limitations

- Cannot return result sets
- Limited to single statement or compound statement
- Runs with definer privileges by default
- Disabled on replica by default (DISABLE ON SLAVE)

### Privilege Requirements

| Object | CREATE Privilege | ALTER Privilege | DROP Privilege | Execute Privilege |
|--------|------------------|-----------------|----------------|-------------------|
| Procedure | CREATE ROUTINE | ALTER ROUTINE | DROP ROUTINE | EXECUTE |
| Function | CREATE ROUTINE | ALTER ROUTINE | DROP ROUTINE | EXECUTE |
| Trigger | TRIGGER | TRIGGER | TRIGGER | N/A |
| Event | EVENT | EVENT | EVENT | N/A |

**Definer vs Invoker Rights:**
- SQL SECURITY DEFINER: Uses definer's privileges
- SQL SECURITY INVOKER: Uses caller's privileges