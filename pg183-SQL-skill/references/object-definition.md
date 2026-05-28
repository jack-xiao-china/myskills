# Object Definition Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-createfunction.html

---

## Function & Procedure Commands

### CREATE FUNCTION

**Purpose**: Define a new function

### Synopsis
```sql
CREATE [ OR REPLACE ] FUNCTION
    name ( [ [ argmode ] [ argname ] argtype [ { DEFAULT | = } default_expr ] [, ...] ] )
    [ RETURNS rettype | RETURNS TABLE ( column_name column_type [, ...] ) ]
    { LANGUAGE lang_name
    | TRANSFORM { FOR TYPE type_name } [, ... ]
    | WINDOW
    | [ EXTERNAL ] SECURITY INVOKER | [ EXTERNAL ] SECURITY DEFINER
    | LEAKPROOF | NOT LEAKPROOF
    | CALLED ON NULL INPUT | RETURNS NULL ON NULL INPUT | STRICT
    | PARALLEL { UNSAFE | RESTRICTED | SAFE }
    | COST execution_cost
    | ROWS result_rows
    | SUPPORT support_function
    | SET configuration_parameter { TO value | = value | FROM CURRENT }
    | AS 'definition'
    | AS 'obj_file', 'link_symbol'
    | sql_body
    } ...
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Function name (schema-qualified) |
| `argmode` | Argument mode: IN, OUT, INOUT, VARIADIC (default: IN) |
| `argname` | Argument name |
| `argtype` | Argument data type (can use `table.column%TYPE`) |
| `default_expr` | Default value if argument omitted |
| `rettype` | Return type (can use `table.column%TYPE`) |
| `LANGUAGE` | Implementation language: sql, c, plpgsql, etc. |
| `WINDOW` | Window function marker |
| `SECURITY INVOKER` | Execute with caller's privileges (default) |
| `SECURITY DEFINER` | Execute with owner's privileges |
| `LEAKPROOK` | Function does not leak info (trusted) |
| `STRICT` | Returns NULL if any argument is NULL |
| `PARALLEL` | Parallel safety: SAFE, RESTRICTED, UNSAFE |
| `COST` | Estimated execution cost (default: 100) |
| `ROWS` | Estimated rows returned (default: 1000) |
| `SET` | Parameter setting during execution |

### Key Constraints
- Must have `USAGE` privilege on argument and return types
- Must have `USAGE` privilege on language
- Function signature: name + argument types (overloading allowed)
- `SECURITY DEFINER`: cannot execute transaction control (COMMIT, ROLLBACK)
- `LEAKPROOK`: evaluated before policy expressions for RLS
- `PARALLEL SAFE`: required for parallel query plans
- Overloading: same name allowed with different argument types

---

### CREATE PROCEDURE

**Purpose**: Define a new procedure

### Synopsis
```sql
CREATE [ OR REPLACE ] PROCEDURE
    name ( [ [ argmode ] [ argname ] argtype [ { DEFAULT | = } default_expr ] [, ...] ] )
    { LANGUAGE lang_name
    | TRANSFORM { FOR TYPE type_name } [, ... ]
    | [ EXTERNAL ] SECURITY INVOKER | [ EXTERNAL ] SECURITY DEFINER
    | SET configuration_parameter { TO value | = value | FROM CURRENT }
    | AS 'definition'
    | AS 'obj_file', 'link_symbol'
    | sql_body
    } ...
```

### Key Differences from Functions
- No `RETURNS` clause (procedures don't return values)
- Called with `CALL` command
- Can execute transaction control statements (COMMIT, ROLLBACK)
- `SECURITY DEFINER` procedures **cannot** execute transaction control

---

### CREATE AGGREGATE

**Purpose**: Define a new aggregate function

### Synopsis
```sql
CREATE [ OR REPLACE ] AGGREGATE name ( [ argmode ] [ argname ] argtype [ , ... ] )
(
    SFUNC = sfunc,
    STYPE = state_data_type
    [ , SSPACE = state_data_size ]
    [ , FINALFUNC = ffunc ]
    [ , FINALFUNC_EXTRA ]
    [ , FINALFUNC_MODIFY = { READ_ONLY | SHAREABLE | READ_WRITE } ]
    [ , COMBINEFUNC = combinefunc ]
    [ , SERIALFUNC = serialfunc ]
    [ , DESERIALFUNC = deserialfunc ]
    [ , INITCOND = initial_condition ]
    [ , MSFUNC = msfunc ]
    [ , MINVFUNC = minvfunc ]
    [ , MSTYPE = mstate_data_type ]
    [ , MSSPACE = mstate_data_size ]
    [ , MFINALFUNC = mffunc ]
    [ , MFINALFUNC_EXTRA ]
    [ , MFINALFUNC_MODIFY = { READ_ONLY | SHAREABLE | READ_WRITE } ]
    [ , MINITCOND = minitial_condition ]
    [ , SORTOP = sort_operator ]
    [ , PARALLEL = { SAFE | RESTRICTED | UNSAFE } ]
)

-- Ordered-set aggregate
CREATE [ OR REPLACE ] AGGREGATE name ( [ [ argmode ] [ argname ] argtype [ , ... ] ]
    ORDER BY [ argmode ] [ argname ] argtype [ , ... ] )
( ... [ , HYPOTHETICAL ] )
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `SFUNC` | State transition function |
| `STYPE` | State data type |
| `FINALFUNC` | Final calculation function |
| `COMBINEFUNC` | Combine two states (for partial aggregation) |
| `INITCOND` | Initial state value |
| `SORTOP` | Sort operator for MIN/MAX optimization |
| `MSFUNC/MINVFUNC` | Moving-aggregate functions |

---

### ALTER FUNCTION / ALTER PROCEDURE / ALTER ROUTINE

**Purpose**: Change definition of function/procedure

### Synopsis
```sql
ALTER FUNCTION name ( [ [ argmode ] [ argname ] argtype [, ...] ] )
    action [ ... ] [ RESTRICT ]

ALTER PROCEDURE name ( [ [ argmode ] [ argname ] argtype [, ...] ] )
    action [ ... ] [ RESTRICT ]

ALTER ROUTINE name ( [ [ argmode ] [ argname ] argtype [, ...] ] )
    action [ ... ] [ RESTRICT ]

where action is one of:
    OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
    RENAME TO new_name
    SET SCHEMA new_schema
    DEPENDS ON EXTENSION extension_name
    [ EXTERNAL ] SECURITY INVOKER | [ EXTERNAL ] SECURITY DEFINER
    LEAKPROOF | NOT LEAKPROOK
    CALLED ON NULL INPUT | RETURNS NULL ON NULL INPUT | STRICT
    PARALLEL { UNSAFE | RESTRICTED | SAFE }
    COST execution_cost
    ROWS result_rows
    SET configuration_parameter { TO value | = value | FROM CURRENT }
    RESET configuration_parameter | RESET ALL
```

---

### DROP FUNCTION / DROP PROCEDURE / DROP ROUTINE

**Purpose**: Remove function/procedure

### Synopsis
```sql
DROP FUNCTION [ IF EXISTS ] name ( [ argmode ] [ argname ] argtype [, ...] )
    [, ...] [ CASCADE | RESTRICT ]

DROP PROCEDURE [ IF EXISTS ] name ( [ argmode ] [ argname ] argtype [, ...] )
    [, ...] [ CASCADE | RESTRICT ]

DROP ROUTINE [ IF EXISTS ] name ( [ [ argmode ] [ argname ] argtype [, ...] ] )
    [, ...] [ CASCADE | RESTRICT ]
```

### Key Constraints
- Argument types required for identification (overloading)
- `DROP ROUTINE` works for both functions and procedures

---

## Operator Commands

### CREATE OPERATOR

**Purpose**: Define a new operator

### Synopsis
```sql
CREATE OPERATOR name (
    FUNCTION = function_name
    [ , LEFTARG = left_type | , RIGHTARG = right_type ]
    [ , COMMUTATOR = com_op ]
    [ , NEGATOR = neg_op ]
    [ , RESTRICT = restriction_selectivity_estimator ]
    [ , JOIN = join_selectivity_estimator ]
    [ , HASHES ]
    [ , MERGES ]
)
```

### Key Constraints
- Operator name: single ASCII symbol or multiple symbols (e.g., `+`, `!==`)
- Must have at least LEFTARG or RIGHTARG (can have both)
- Function must exist before operator
- `COMMUTATOR` and `NEGATOR` pairs need special handling (shell entries)
- `HASHES` requires hashable equality operator
- `MERGES` requires merge-joinable operator

---

### ALTER OPERATOR

**Purpose**: Change operator definition

### Synopsis
```sql
ALTER OPERATOR name ( { left_type | NONE } , right_type )
    OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER OPERATOR name ( { left_type | NONE } , right_type )
    SET SCHEMA new_schema
ALTER OPERATOR name ( { left_type | NONE } , right_type )
    ADD LEFTARG type_name [ COMMUTATOR com_op_name ] [ NEGATOR neg_op_name ]
ALTER OPERATOR name ( { left_type | NONE } , right_type )
    ADD RIGHTARG type_name [ COMMUTATOR com_op_name ] [ NEGATOR neg_op_name ]
```

---

### DROP OPERATOR

**Purpose**: Remove an operator

### Synopsis
```sql
DROP OPERATOR [ IF EXISTS ] name ( { left_type | NONE } , right_type ) [, ...]
    [ CASCADE | RESTRICT ]
```

---

### CREATE OPERATOR CLASS

**Purpose**: Define a new operator class for indexing

### Synopsis
```sql
CREATE OPERATOR CLASS name [ DEFAULT ] FOR TYPE data_type USING index_method
    [ FAMILY family_name ] AS
    { OPERATOR strategy_number operator_name [ ( op_type, op_type ) ]
        [ FOR SEARCH | FOR ORDER BY sort_family_name ]
    | FUNCTION support_number [ ( op_type [, op_type ] ) ]
        function_name ( argument_type [, ...] )
    | STORAGE storage_type
    } [, ... ]
```

### Index Methods
| Method | Strategy Numbers | Support Functions |
|--------|-----------------|-------------------|
| B-tree | 1-5 (lt, le, eq, ge, gt) | 1-5 (compare, etc.) |
| Hash | 1 (equal) | 1 (hash) |
| GiST | Various | Various |
| SP-GiST | Various | Various |
| GIN | Various | Various |
| BRIN | Various | Various |

---

### CREATE OPERATOR FAMILY

**Purpose**: Define a new operator family

### Synopsis
```sql
CREATE OPERATOR FAMILY name USING index_method
```

---

## Trigger Commands

### CREATE TRIGGER

**Purpose**: Define a new trigger

### Synopsis
```sql
CREATE [ OR REPLACE ] [ CONSTRAINT ] TRIGGER name
    { BEFORE | AFTER | INSTEAD OF } { event [ OR ... ] }
    ON table_name
    [ FROM referenced_table_name ]
    [ NOT DEFERRABLE | [ DEFERRABLE ] [ INITIALLY IMMEDIATE | INITIALLY DEFERRED ] ]
    [ REFERENCING { { OLD | NEW } TABLE [ AS ] transition_relation_name } [ ... ] ]
    [ FOR [ EACH ] { ROW | STATEMENT } ]
    [ WHEN ( condition ) ]
    EXECUTE { FUNCTION | PROCEDURE } function_name ( arguments )

where event can be one of:
    INSERT | UPDATE [ OF column_name [, ... ] ] | DELETE | TRUNCATE
```

### Trigger Types
| Timing | Row-level | Statement-level |
|--------|-----------|-----------------|
| BEFORE | Tables, foreign tables | Tables, views, foreign tables |
| AFTER | Tables, foreign tables | Tables, foreign tables |
| INSTEAD OF | Views | Tables, views, foreign tables |

### Key Constraints
- Must have `TRIGGER` privilege on table
- Must have `EXECUTE` privilege on trigger function
- `CONSTRAINT` triggers: must be AFTER ROW on plain tables
- `INSTEAD OF` triggers: only on views, must be FOR EACH ROW
- `TRUNCATE` triggers: only FOR EACH STATEMENT
- `WHEN` condition: cannot contain subqueries
- Multiple triggers: fire in alphabetical order by name
- Partitioned tables: clone triggers created on partitions

---

### ALTER TRIGGER

**Purpose**: Change trigger definition

### Synopsis
```sql
ALTER TRIGGER name ON table_name RENAME TO new_name
ALTER TRIGGER name ON table_name [ NO ] DEPENDS ON EXTENSION extension_name
```

---

### DROP TRIGGER

**Purpose**: Remove a trigger

### Synopsis
```sql
DROP TRIGGER [ IF EXISTS ] name ON table_name [ CASCADE | RESTRICT ]
```

---

## Rule Commands

### CREATE RULE

**Purpose**: Define a new rewrite rule

### Synopsis
```sql
CREATE [ OR REPLACE ] RULE name AS ON event TO table_name
    [ WHERE condition ]
    DO [ ALSO | INSTEAD ] { NOTHING | command | ( command ; command ... ) }

where event can be one of:
    SELECT | INSERT | UPDATE | DELETE
```

### Key Constraints
- Must own the table
- ON SELECT rules must be named `_RETURN`, must be unconditional INSTEAD
- ON SELECT rules implement views
- Conditional rules require unconditional INSTEAD rule for view updates
- INSTEAD OF triggers often preferred over rules
- INSERT with ON CONFLICT cannot be used on tables with INSERT/UPDATE rules

---

### ALTER RULE / DROP RULE

```sql
ALTER RULE name ON table_name RENAME TO new_name
DROP RULE [ IF EXISTS ] name ON table_name [ CASCADE | RESTRICT ]
```

---

## Collation Commands

### CREATE COLLATION

**Purpose**: Define a new collation

### Synopsis
```sql
CREATE COLLATION [ IF NOT EXISTS ] name (
    [ LOCALE = locale ]
    [ LC_COLLATE = lc_collate ]
    [ LC_CTYPE = lc_ctype ]
    [ PROVIDER = provider ]
    [ DETERMINISTIC = boolean ]
    [ RULES = rules ]
    [ VERSION = version ]
)

CREATE COLLATION [ IF EXISTS ] name FROM existing_collation
```

### Providers
| Provider | Description |
|----------|-------------|
| `builtin` | Built-in collations (C, C.UTF-8, PG_UNICODE_FAST) |
| `libc` | Operating system locale (default) |
| `icu` | ICU library (if server built with ICU) |

---

### ALTER COLLATION / DROP COLLATION

```sql
ALTER COLLATION name REFRESH VERSION
ALTER COLLATION name RENAME TO new_name
ALTER COLLATION name SET SCHEMA new_schema
ALTER COLLATION name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }

DROP COLLATION [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

---

## Examples

### CREATE FUNCTION
```sql
-- Basic SQL function
CREATE FUNCTION add(integer, integer) RETURNS integer
    AS 'SELECT $1 + $2'
    LANGUAGE SQL
    IMMUTABLE
    RETURNS NULL ON NULL INPUT;

-- PL/pgSQL function with security definer
CREATE FUNCTION check_password(uname TEXT, pass TEXT)
    RETURNS BOOLEAN
    LANGUAGE plpgsql
    SECURITY DEFINER
    SET search_path = admin, pg_temp
    AS $$ ... $$;

-- Function with default argument
CREATE FUNCTION sum_n(x integer, y integer DEFAULT 0)
    RETURNS integer
    AS $$ SELECT x + y $$ LANGUAGE SQL;
```

### CREATE PROCEDURE
```sql
CREATE PROCEDURE insert_data(a integer, b integer)
    LANGUAGE SQL
    AS $$ INSERT INTO tbl VALUES (a); INSERT INTO tbl VALUES (b); $$;

-- Procedure with transaction control
CALL insert_data(1, 2);
COMMIT;
```

### CREATE AGGREGATE
```sql
CREATE AGGREGATE myavg (numeric) (
    SFUNC = avg_state_trans,
    STYPE = numeric[],
    INITCOND = '{0,0}'
);
```

### CREATE OPERATOR
```sql
CREATE OPERATOR === (
    LEFTARG = box,
    RIGHTARG = box,
    FUNCTION = area_equal_function,
    COMMUTATOR = ===,
    NEGATOR = !==,
    HASHES,
    MERGES
);
```

### CREATE TRIGGER
```sql
-- Before trigger with WHEN condition
CREATE TRIGGER check_update BEFORE UPDATE ON accounts
    FOR EACH ROW
    WHEN (OLD.balance IS DISTINCT FROM NEW.balance)
    EXECUTE FUNCTION check_account_update();

-- After trigger with transition relation
CREATE TRIGGER audit_insert AFTER INSERT ON orders
    REFERENCING NEW TABLE AS inserted
    FOR EACH STATEMENT
    EXECUTE FUNCTION audit_orders();
```

### CREATE COLLATION
```sql
-- From OS locale
CREATE COLLATION french (locale = 'fr_FR.utf8');

-- ICU with custom rules
CREATE COLLATION german_phonebook (provider = icu, locale = 'de-u-co-phonebk');
```

---

## Key Limits and Constraints Summary

| Object | Constraint | Limit |
|--------|------------|-------|
| Function name | Identifier length | 63 bytes |
| Argument count | Max arguments | Limited by memory |
| COST value | Execution cost estimate | Positive integer |
| ROWS value | Result rows estimate | Positive integer |
| Operator name | Symbol characters | ASCII symbols |
| Trigger name | Per table | Must be unique |
| Collation name | Identifier length | 63 bytes |

### Privilege Requirements
| Command | Required Privilege |
|---------|-------------------|
| CREATE FUNCTION | USAGE on types, language |
| CREATE PROCEDURE | USAGE on types, language |
| CREATE OPERATOR | Execute on functions |
| CREATE OPERATOR CLASS | Superuser (currently) |
| CREATE TRIGGER | TRIGGER on table, EXECUTE on function |
| CREATE RULE | Own the table |
| CREATE COLLATION | CREATE on schema |

---

## See Also

- type-definition.md (for types used in functions)
- security-access.md (for privileges)
- transaction-control.md (for procedures with transaction control)