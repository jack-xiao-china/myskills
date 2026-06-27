# Object Definition Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-createfunction.html

---

## Contents

- [Function & Procedure Commands](#function--procedure-commands)
  - [CREATE FUNCTION](#create-function)
  - [CREATE PROCEDURE](#create-procedure)
  - [CREATE AGGREGATE](#create-aggregate)
  - [ALTER AGGREGATE](#alter-aggregate)
  - [DROP AGGREGATE](#drop-aggregate)
  - [ALTER FUNCTION / ALTER PROCEDURE / ALTER ROUTINE](#alter-function--alter-procedure--alter-routine)
  - [DROP FUNCTION / DROP PROCEDURE / DROP ROUTINE](#drop-function--drop-procedure--drop-routine)
- [Operator Commands](#operator-commands)
  - [CREATE OPERATOR](#create-operator)
  - [ALTER OPERATOR](#alter-operator)
  - [DROP OPERATOR](#drop-operator)
  - [CREATE OPERATOR CLASS](#create-operator-class)
  - [ALTER OPERATOR CLASS](#alter-operator-class)
  - [DROP OPERATOR CLASS](#drop-operator-class)
  - [CREATE OPERATOR FAMILY](#create-operator-family)
  - [ALTER OPERATOR FAMILY](#alter-operator-family)
  - [DROP OPERATOR FAMILY](#drop-operator-family)
- [Trigger Commands](#trigger-commands)
  - [CREATE TRIGGER](#create-trigger)
  - [ALTER TRIGGER](#alter-trigger)
  - [DROP TRIGGER](#drop-trigger)
- [Rule Commands](#rule-commands)
  - [CREATE RULE](#create-rule)
  - [ALTER RULE / DROP RULE](#alter-rule--drop-rule)
- [Collation Commands](#collation-commands)
  - [CREATE COLLATION](#create-collation)
  - [ALTER COLLATION / DROP COLLATION](#alter-collation--drop-collation)
- [Conversion Commands](#conversion-commands)
  - [CREATE CONVERSION](#create-conversion)
  - [ALTER CONVERSION](#alter-conversion)
  - [DROP CONVERSION](#drop-conversion)
- [Transform Commands](#transform-commands)
  - [CREATE TRANSFORM](#create-transform)
  - [ALTER TRANSFORM](#alter-transform)
  - [DROP TRANSFORM](#drop-transform)
- [Examples](#examples)
- [Key Limits and Constraints Summary](#key-limits-and-constraints-summary)
- [See Also](#see-also)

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

### ALTER AGGREGATE

**Purpose**: Change the definition of an aggregate function (rename, reassign owner, or move schema)

### Synopsis
```sql
ALTER AGGREGATE name ( aggregate_signature ) RENAME TO new_name
ALTER AGGREGATE name ( aggregate_signature )
    OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER AGGREGATE name ( aggregate_signature ) SET SCHEMA new_schema

where aggregate_signature is:
    *
  | [ argmode ] [ argname ] argtype [ , ... ]
  | [ [ argmode ] [ argname ] argtype [ , ... ] ] ORDER BY [ argmode ] [ argname ] argtype [ , ... ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name (optionally schema-qualified) of an existing aggregate function |
| `aggregate_signature` | Input argument types that identify the aggregate (overloading); `*` for a zero-argument aggregate; `ORDER BY` separates direct vs aggregated args for ordered-set aggregates |
| `argmode` | Argument mode: IN or VARIADIC (default IN) |
| `argname` | Argument name (ignored — only argument data types determine identity) |
| `argtype` | Input data type the aggregate operates on |
| `new_name` | New name of the aggregate function |
| `new_owner` | New owner of the aggregate function |
| `new_schema` | New schema for the aggregate function |

### Key Constraints
- You must own the aggregate function to use `ALTER AGGREGATE`
- To change the schema, you must also have `CREATE` privilege on the new schema
- To alter the owner, you must be able to `SET ROLE` to the new owning role, and that role must have `CREATE` privilege on the aggregate function's schema (this enforces that an owner change is no more powerful than dropping and recreating the aggregate). A superuser can alter ownership of any aggregate function anyway
- The **aggregate signature** (input argument data types) is required to identify the aggregate — argument **names are ignored**; only the data types determine identity. This is what distinguishes overloaded aggregates sharing the same name
- Ordered-set aggregates: write `ORDER BY` between the direct and aggregated argument specifications, in the same style as `CREATE AGGREGATE`. An abbreviated form omits `ORDER BY` and merges the two lists into one; if `VARIADIC "any"` was used in both the direct and aggregated argument lists, write `VARIADIC "any"` only once
- `ALTER AGGREGATE` can only rename / reassign owner / relocate schema — the state transition function, final function, state type, and other structural properties cannot be changed here (drop and recreate to change those)
- No `ALTER AGGREGATE` statement in the SQL standard

### Examples
```sql
-- Rename the aggregate myavg for type integer to my_average
ALTER AGGREGATE myavg(integer) RENAME TO my_average;

-- Change the owner of myavg for type integer to joe
ALTER AGGREGATE myavg(integer) OWNER TO joe;

-- Move the ordered-set aggregate mypercentile (direct float8, aggregated integer) into myschema
ALTER AGGREGATE mypercentile(float8 ORDER BY integer) SET SCHEMA myschema;

-- Abbreviated form (also valid)
ALTER AGGREGATE mypercentile(float8, integer) SET SCHEMA myschema;
```

---

### DROP AGGREGATE

**Purpose**: Remove an aggregate function

### Synopsis
```sql
DROP AGGREGATE [ IF EXISTS ] name ( aggregate_signature ) [, ...] [ CASCADE | RESTRICT ]

where aggregate_signature is:
    *
  | [ argmode ] [ argname ] argtype [ , ... ]
  | [ [ argmode ] [ argname ] argtype [ , ... ] ] ORDER BY [ argmode ] [ argname ] argtype [ , ... ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the aggregate does not exist; issue a notice instead |
| `name` | Name (optionally schema-qualified) of an existing aggregate function |
| `aggregate_signature` | Input argument types that identify the aggregate; `*` for a zero-argument aggregate; `ORDER BY` separates direct vs aggregated args for ordered-set aggregates |
| `argmode` | Argument mode: IN or VARIADIC (default IN) |
| `argname` | Argument name (ignored — only argument data types determine identity) |
| `argtype` | Input data type the aggregate operates on |
| `CASCADE` | Automatically drop objects that depend on the aggregate (e.g., views using it), and in turn all objects depending on those |
| `RESTRICT` | Refuse to drop if any objects depend on the aggregate (default) |

### Key Constraints
- You must be the owner of the aggregate function to drop it
- The **aggregate signature** (input argument types) is required to locate the aggregate — argument **names are ignored**; only the data types determine identity. Use `*` for a zero-argument aggregate and `ORDER BY` between the direct and aggregated arguments for an ordered-set aggregate
- Multiple aggregates can be dropped in one command: `DROP AGGREGATE a(...), b(...)` — the signatures are evaluated left to right
- `RESTRICT` (the default) fails if any dependent objects exist; use `CASCADE` to remove dependents. Any object that depends on the aggregate — for example a view that uses it, or an operator/operator-class member built on top of it (e.g., aggregates referenced via objects depending on `CREATE OPERATOR`-style machinery) — forces `CASCADE` for the drop to succeed
- Ordered-set aggregate signature alternatives are described under `ALTER AGGREGATE`
- No `DROP AGGREGATE` statement in the SQL standard

### Examples
```sql
-- Remove the aggregate myavg for type integer
DROP AGGREGATE myavg(integer);

-- Remove a hypothetical-set aggregate taking variadic ordering + direct args
DROP AGGREGATE myrank(VARIADIC "any" ORDER BY VARIADIC "any");

-- Remove multiple aggregates in one command
DROP AGGREGATE myavg(integer), myavg(bigint);

-- Drop along with dependent objects (e.g., a view using the aggregate)
DROP AGGREGATE myavg(integer) CASCADE;
```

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

### ALTER OPERATOR CLASS

**Purpose**: Change the definition of an operator class (rename, owner, schema)

### Synopsis
```sql
ALTER OPERATOR CLASS name USING index_method RENAME TO new_name
ALTER OPERATOR CLASS name USING index_method
    OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER OPERATOR CLASS name USING index_method SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name (optionally schema-qualified) of an existing operator class |
| `index_method` | Index access method the operator class is for (btree, hash, gist, etc.) |
| `new_name` | New name of the operator class |
| `new_owner` | New owner of the operator class |
| `new_schema` | New schema for the operator class |

### Key Constraints
- You must own the operator class to use `ALTER OPERATOR CLASS`
- To alter the owner, you must be able to `SET ROLE` to the new owning role, and that role must have `CREATE` privilege on the operator class's schema
- A superuser can alter ownership of any operator class anyway
- `ALTER OPERATOR CLASS` can only rename/reassign/ relocate the class — to add or remove operators and support functions, use `ALTER OPERATOR FAMILY` (opclass members are managed at the family level)
- An operator class belongs to exactly one operator family (explicit via `FAMILY`, or implicitly created); the opclass cannot be moved between families via this command
- Identifier length limit: 63 bytes (name, schema)
- No `ALTER OPERATOR CLASS` statement in the SQL standard

### Examples
```sql
ALTER OPERATOR CLASS widget_ops USING btree RENAME TO box_ops;
ALTER OPERATOR CLASS widget_ops USING btree OWNER TO joe;
ALTER OPERATOR CLASS widget_ops USING btree SET SCHEMA myschema;
```

---

### DROP OPERATOR CLASS

**Purpose**: Remove an operator class

### Synopsis
```sql
DROP OPERATOR CLASS [ IF EXISTS ] name USING index_method [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the operator class does not exist; issue a notice instead |
| `name` | Name (optionally schema-qualified) of an existing operator class |
| `index_method` | Index access method the operator class is for |
| `CASCADE` | Automatically drop objects that depend on the operator class (e.g., indexes), and in turn all objects depending on those |
| `RESTRICT` | Refuse to drop if any objects depend on the operator class (default) |

### Key Constraints
- You must be the owner of the operator class to drop it
- `DROP OPERATOR CLASS` does **not** drop any of the operators or functions referenced by the class — only the class definition itself
- If any indexes depend on the operator class, you must specify `CASCADE` for the drop to complete; otherwise `RESTRICT` (the default) fails
- `DROP OPERATOR CLASS` will **not** drop the containing operator family, even if the family was implicitly created by `CREATE OPERATOR CLASS` and is now empty — an empty family is harmless; to remove it use `DROP OPERATOR FAMILY` (or prefer `DROP OPERATOR FAMILY` in the first place, which drops contained classes)
- Relationship: an operator class is a member of an operator family; dropping the class leaves the family (and any "loose" cross-data-type members) intact
- No `DROP OPERATOR CLASS` statement in the SQL standard

### Examples
```sql
-- Drop the B-tree operator class widget_ops (fails if indexes depend on it)
DROP OPERATOR CLASS widget_ops USING btree;

-- Force-drop along with any dependent indexes
DROP OPERATOR CLASS widget_ops USING btree CASCADE;
```

---

### CREATE OPERATOR FAMILY

**Purpose**: Define a new operator family

### Synopsis
```sql
CREATE OPERATOR FAMILY name USING index_method
```

---

### ALTER OPERATOR FAMILY

**Purpose**: Change the definition of an operator family — add/remove operators and support functions, rename, reassign owner, or move schema

### Synopsis
```sql
ALTER OPERATOR FAMILY name USING index_method ADD
    { OPERATOR strategy_number operator_name ( op_type, op_type )
          [ FOR SEARCH | FOR ORDER BY sort_family_name ]
    | FUNCTION support_number [ ( op_type [, op_type ] ) ]
          function_name [ ( argument_type [, ...] ) ]
    } [, ...]

ALTER OPERATOR FAMILY name USING index_method DROP
    { OPERATOR strategy_number ( op_type [, op_type ] )
    | FUNCTION support_number ( op_type [, op_type ] )
    } [, ...]

ALTER OPERATOR FAMILY name USING index_method RENAME TO new_name
ALTER OPERATOR FAMILY name USING index_method
    OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER OPERATOR FAMILY name USING index_method SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name (optionally schema-qualified) of an existing operator family |
| `index_method` | Index access method the operator family is for |
| `strategy_number` | Index method's strategy number for an operator in the family |
| `operator_name` | Name (optionally schema-qualified) of an associated operator |
| `op_type` | Operand data type(s) of the operator (or `NONE` for a prefix operator). In `ADD`/`DROP FUNCTION`, the operand type(s) the function supports; must always be specified (unlike `CREATE OPERATOR CLASS`) |
| `sort_family_name` | Name of an existing btree operator family describing the sort ordering for an ordering operator; default `FOR SEARCH` if omitted |
| `support_number` | Index method's support function number for a function in the family |
| `function_name` | Name (optionally schema-qualified) of an index method support function |
| `argument_type` | Parameter data type(s) of the function |
| `new_name` | New name of the operator family |
| `new_owner` | New owner of the operator family |
| `new_schema` | New schema for the operator family |

### Key Constraints
- **Superuser required** to use `ALTER OPERATOR FAMILY` (an erroneous definition could confuse or crash the server)
- Operators/functions added via `ALTER OPERATOR FAMILY` are **"loose" members** of the family — compatible with the family's semantics but not required for any specific index. Members required for a specific index must be declared as part of an operator class (`CREATE OPERATOR CLASS`) instead
- Loose family members can be dropped at any time; **operator class members cannot** be dropped without dropping the whole class and any indexes that depend on it
- The `DROP` syntax only specifies the "slot" (strategy/support number + input data type(s)) — the operator/function name is **not** mentioned
- For `DROP FUNCTION`, specify the input data type(s) the function is intended to support; for GiST/SP-GiST/GIN this may differ from the function's actual argument types
- PostgreSQL does **not** verify that the family includes all operators/functions required by the index method, nor that they form a self-consistent set — defining a valid family is the user's responsibility
- Including a function/operator in a family is tantamount to granting `PUBLIC` `EXECUTE` on it (the index machinery does not check access permissions before using them)
- Operators should **not** be defined by SQL functions — SQL functions are likely to be inlined into the calling query, preventing the optimizer from recognizing index matches
- Typical pattern: single-data-type operators/functions belong in operator classes; cross-data-type operators/functions are loose family members
- The `OPERATOR` and `FUNCTION` clauses may appear in any order
- No `ALTER OPERATOR FAMILY` statement in the SQL standard

### Examples
```sql
-- Add cross-data-type B-tree operators and support functions to integer_ops
ALTER OPERATOR FAMILY integer_ops USING btree ADD
  -- int4 vs int2
  OPERATOR 1 < (int4, int2) ,
  OPERATOR 2 <= (int4, int2) ,
  OPERATOR 3 = (int4, int2) ,
  OPERATOR 4 >= (int4, int2) ,
  OPERATOR 5 > (int4, int2) ,
  FUNCTION 1 btint42cmp(int4, int2) ,
  -- int2 vs int4
  OPERATOR 1 < (int2, int4) ,
  OPERATOR 2 <= (int2, int4) ,
  OPERATOR 3 = (int2, int4) ,
  OPERATOR 4 >= (int2, int4) ,
  OPERATOR 5 > (int2, int4) ,
  FUNCTION 1 btint24cmp(int2, int4) ;

-- Remove the same entries (drop by slot, not by name)
ALTER OPERATOR FAMILY integer_ops USING btree DROP
  OPERATOR 1 (int4, int2) ,
  OPERATOR 2 (int4, int2) ,
  OPERATOR 3 (int4, int2) ,
  OPERATOR 4 (int4, int2) ,
  OPERATOR 5 (int4, int2) ,
  FUNCTION 1 (int4, int2) ,
  OPERATOR 1 (int2, int4) ,
  OPERATOR 2 (int2, int4) ,
  OPERATOR 3 (int2, int4) ,
  OPERATOR 4 (int2, int4) ,
  OPERATOR 5 (int2, int4) ,
  FUNCTION 1 (int2, int4) ;

ALTER OPERATOR FAMILY integer_ops USING btree RENAME TO int_ops;
ALTER OPERATOR FAMILY integer_ops USING btree OWNER TO joe;
ALTER OPERATOR FAMILY integer_ops USING btree SET SCHEMA myschema;
```

---

### DROP OPERATOR FAMILY

**Purpose**: Remove an operator family (and the operator classes it contains)

### Synopsis
```sql
DROP OPERATOR FAMILY [ IF EXISTS ] name USING index_method [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the operator family does not exist; issue a notice instead |
| `name` | Name (optionally schema-qualified) of an existing operator family |
| `index_method` | Index access method the operator family is for |
| `CASCADE` | Automatically drop objects that depend on the family (e.g., indexes using contained classes), and in turn all objects depending on those |
| `RESTRICT` | Refuse to drop if any objects depend on the family (default) |

### Key Constraints
- You must be the owner of the operator family to drop it
- `DROP OPERATOR FAMILY` drops any **operator classes contained in the family**, but does **not** drop the operators or functions referenced by the family
- If any indexes depend on operator classes within the family, you must specify `CASCADE` for the drop to complete; otherwise `RESTRICT` (the default) fails
- Prefer `DROP OPERATOR FAMILY` over `DROP OPERATOR CLASS` when the family was implicitly created and is now empty — it cleans up both the class and the family in one step
- No `DROP OPERATOR FAMILY` statement in the SQL standard

### Examples
```sql
-- Drop the B-tree operator family float_ops (fails if indexes depend on contained classes)
DROP OPERATOR FAMILY float_ops USING btree;

-- Force-drop along with any dependent indexes
DROP OPERATOR FAMILY float_ops USING btree CASCADE;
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

## Conversion Commands

### CREATE CONVERSION

**Purpose**: Define a new encoding conversion between two character set encodings

### Synopsis
```sql
CREATE [ DEFAULT ] CONVERSION name
    FOR source_encoding TO dest_encoding FROM function_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `DEFAULT` | Marks this conversion as the default for this source→destination encoding pair (used for automatic client/server encoding conversion). Only one default per schema per encoding pair |
| `name` | Conversion name (schema-qualified allowed); must be unique within a schema |
| `source_encoding` | Source encoding name (cannot be `SQL_ASCII`) |
| `dest_encoding` | Destination encoding name (cannot be `SQL_ASCII`) |
| `function_name` | Conversion function (schema-qualified allowed); must have signature `conv_proc(integer, integer, cstring, internal, internal, integer, boolean) RETURNS integer` |

### Key Constraints
- You must have `EXECUTE` privilege on the function and `CREATE` privilege on the destination schema
- The conversion function must follow the fixed signature:
  - `conv_proc(integer, integer, cstring, internal, internal, integer, boolean) RETURNS integer`
  - Return value = number of source bytes successfully converted
  - If the last (boolean) argument is `false`, the function must throw an error on invalid input, and the return value always equals the source string length
- Neither the source nor the destination encoding can be `SQL_ASCII` (behavior is hard-wired for that pseudo-encoding)
- For automatic client/server encoding conversion via `DEFAULT`, **two** conversions must be defined: A→B and B→A
- Conversion name must be unique within its schema; identifier length limit 63 bytes
- `CREATE CONVERSION` is a PostgreSQL extension (the SQL standard has a similar `CREATE TRANSLATION` statement)

### Examples
```sql
-- Create a conversion from UTF8 to LATIN1 using myfunc
CREATE CONVERSION myconv FOR 'UTF8' TO 'LATIN1' FROM myfunc;

-- Mark as default for automatic client/server conversion
CREATE DEFAULT CONVERSION myconv FOR 'UTF8' TO 'LATIN1' FROM myfunc;
```

---

### ALTER CONVERSION

**Purpose**: Change the definition of a conversion (rename, owner, schema)

### Synopsis
```sql
ALTER CONVERSION name RENAME TO new_name
ALTER CONVERSION name
    OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER CONVERSION name SET SCHEMA new_schema
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name (optionally schema-qualified) of an existing conversion |
| `new_name` | New name of the conversion |
| `new_owner` | New owner of the conversion |
| `new_schema` | New schema for the conversion |

### Key Constraints
- You must own the conversion to use `ALTER CONVERSION`
- To alter the owner, you must be able to `SET ROLE` to the new owning role, and that role must have `CREATE` privilege on the conversion's schema
- A superuser can alter ownership of any conversion anyway
- `ALTER CONVERSION` can only rename/reassign/relocate — the source/destination encodings and conversion function cannot be changed (drop and recreate to change those)
- Identifier length limit: 63 bytes (name, schema)
- No `ALTER CONVERSION` statement in the SQL standard

### Examples
```sql
ALTER CONVERSION iso_8859_1_to_utf8 RENAME TO latin1_to_unicode;
ALTER CONVERSION iso_8859_1_to_utf8 OWNER TO joe;
ALTER CONVERSION iso_8859_1_to_utf8 SET SCHEMA myschema;
```

---

### DROP CONVERSION

**Purpose**: Remove a previously defined conversion

### Synopsis
```sql
DROP CONVERSION [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the conversion does not exist; issue a notice instead |
| `name` | Name of the conversion (schema-qualified allowed) |
| `CASCADE` | Automatically drop objects that depend on the conversion (no effect — see constraints) |
| `RESTRICT` | Refuse to drop if any objects depend on the conversion (default; no effect — see constraints) |

### Key Constraints
- You must own the conversion to drop it
- `CASCADE` and `RESTRICT` have **no effect** on conversions, because there are no dependencies on conversions
- No `DROP CONVERSION` statement in the SQL standard (the standard has `DROP TRANSLATION`)

### Examples
```sql
DROP CONVERSION myname;
DROP CONVERSION IF EXISTS myconv;
```

---

## Transform Commands

### CREATE TRANSFORM

**Purpose**: Define a new transform that adapts a data type to a procedural language (for external-language function arguments and return values)

### Synopsis
```sql
CREATE [ OR REPLACE ] TRANSFORM FOR type_name LANGUAGE lang_name (
    FROM SQL WITH FUNCTION from_sql_function_name [ (argument_type [, ...]) ],
    TO SQL WITH FUNCTION to_sql_function_name [ (argument_type [, ...]) ]
);
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `type_name` | Name of the data type the transform is for |
| `lang_name` | Name of the procedural language the transform is for (e.g., `plpython3u`) |
| `from_sql_function_name` | Function converting the type from the SQL environment to the language; must take one `internal` argument and return `internal`. Invoked on the arguments of a function written in the language |
| `to_sql_function_name` | Function converting the type from the language to the SQL environment; must take one `internal` argument and return the transform's type. Invoked on the return value of a function written in the language |
| `argument_type` | Optional argument type list to disambiguate overloaded functions; if omitted the name must be unique in its schema |

### Key Constraints
- To create a transform you must: **own and have `USAGE`** on the type, have `USAGE` on the language, and **own and have `EXECUTE`** on the from-SQL and to-SQL functions (if specified)
- It is **not necessary to provide both** functions. If one is omitted, the language-specific default behavior is used when needed (to block a direction entirely, write a function that always errors out)
- The from-SQL function must take `internal` and return `internal`; the actual argument is the transform's type, and the function should be coded as if it were (declaring an SQL-level function returning `internal` requires at least one `internal` argument)
- The to-SQL function must take `internal` and return the transform's type; the actual argument value is language-implementation-specific
- `CREATE OR REPLACE TRANSFORM` creates a new transform or replaces an existing definition
- Transforms are typically packaged inside extensions (see contrib for real-world examples)
- This form of `CREATE TRANSFORM` is a PostgreSQL extension. The SQL standard's `CREATE TRANSFORM` is for adapting data types to **client** languages, which PostgreSQL does not support
- Identifier length limit: 63 bytes (type name, language name, function names)

### Examples
```sql
-- Set up type and language
CREATE TYPE hstore ...;
CREATE EXTENSION plpython3u;

-- Conversion functions (typically C, IMMUTABLE, STRICT)
CREATE FUNCTION hstore_to_plpython(val internal) RETURNS internal
    LANGUAGE C STRICT IMMUTABLE AS ...;
CREATE FUNCTION plpython_to_hstore(val internal) RETURNS hstore
    LANGUAGE C STRICT IMMUTABLE AS ...;

-- Connect them via a transform
CREATE TRANSFORM FOR hstore LANGUAGE plpython3u (
    FROM SQL WITH FUNCTION hstore_to_plpython(internal),
    TO SQL WITH FUNCTION plpython_to_hstore(internal)
);
```

---

### ALTER TRANSFORM

> **Note**: PostgreSQL does not provide an `ALTER TRANSFORM` command. To modify a transform, use `CREATE OR REPLACE TRANSFORM`, or `DROP TRANSFORM` followed by `CREATE TRANSFORM`. To change the type or language a transform is bound to, use `ALTER TYPE` / `ALTER LANGUAGE`.

### Synopsis
```sql
-- No ALTER TRANSFORM command exists. Use CREATE OR REPLACE TRANSFORM to replace a transform:
CREATE OR REPLACE TRANSFORM FOR type_name LANGUAGE lang_name (
    FROM SQL WITH FUNCTION from_sql_function_name [ (argument_type [, ...]) ],
    TO SQL WITH FUNCTION to_sql_function_name [ (argument_type [, ...]) ]
);
```

### Key Constraints
- There is no `ALTER TRANSFORM` statement in PostgreSQL 18.3
- To modify an existing transform, use `CREATE OR REPLACE TRANSFORM`, which replaces the previous definition
- To change only the owner/schema of the underlying type or language, alter those objects directly (`ALTER TYPE`, `ALTER LANGUAGE`); the transform follows the type/language it references

---

### DROP TRANSFORM

**Purpose**: Remove a previously defined transform

### Synopsis
```sql
DROP TRANSFORM [ IF EXISTS ] FOR type_name LANGUAGE lang_name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the transform does not exist; issue a notice instead |
| `type_name` | Name of the data type of the transform |
| `lang_name` | Name of the language of the transform |
| `CASCADE` | Automatically drop objects that depend on the transform, and in turn all objects depending on those |
| `RESTRICT` | Refuse to drop if any objects depend on the transform (default) |

### Key Constraints
- You must own the type and the language to drop a transform (same privileges required to create one)
- `DROP TRANSFORM` removes the transform binding; it does **not** drop the type, the language, or the from/to-SQL functions
- This form of `DROP TRANSFORM` is a PostgreSQL extension

### Examples
```sql
DROP TRANSFORM FOR hstore LANGUAGE plpython3u;
DROP TRANSFORM IF EXISTS FOR hstore LANGUAGE plpython3u CASCADE;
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
| Operator class name | Identifier length | 63 bytes |
| Operator family name | Identifier length | 63 bytes |
| Conversion name | Unique within schema | 63 bytes |
| Transform type/language | Identifier length | 63 bytes |

### Privilege Requirements
| Command | Required Privilege |
|---------|-------------------|
| CREATE FUNCTION | USAGE on types, language |
| CREATE PROCEDURE | USAGE on types, language |
| CREATE OPERATOR | Execute on functions |
| CREATE OPERATOR CLASS | Superuser (currently) |
| ALTER OPERATOR CLASS | Own the operator class; SET ROLE + CREATE on schema for owner change |
| DROP OPERATOR CLASS | Own the operator class |
| CREATE OPERATOR FAMILY | Superuser (currently) |
| ALTER OPERATOR FAMILY | Superuser |
| DROP OPERATOR FAMILY | Own the operator family |
| CREATE CONVERSION | EXECUTE on function, CREATE on schema |
| ALTER CONVERSION | Own the conversion; SET ROLE + CREATE on schema for owner change |
| DROP CONVERSION | Own the conversion |
| CREATE TRANSFORM | Own + USAGE on type, USAGE on language, own + EXECUTE on from/to functions |
| DROP TRANSFORM | Own the type and the language |
| CREATE TRIGGER | TRIGGER on table, EXECUTE on function |
| CREATE RULE | Own the table |
| CREATE COLLATION | CREATE on schema |

---

## See Also

- type-definition.md (for types used in functions)
- security-access.md (for privileges)
- transaction-control.md (for procedures with transaction control)
- `../testing/domains/functions-operators.md` (volatility, SECURITY DEFINER, LEAKPROOF, polymorphic)
- `../testing/factors/function-volatility.md` (IMMUTABLE/STABLE/VOLATILE cross-domain)
- `../testing/factors/parallel-safety.md` (PARALLEL SAFE/RESTRICTED/UNSAFE)