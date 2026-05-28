# Security/Access Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-grant.html

---

## GRANT

**Purpose**: Define access privileges

### Synopsis

#### Privileges on Tables/Views
```sql
GRANT { { SELECT | INSERT | UPDATE | DELETE | TRUNCATE | REFERENCES | TRIGGER | MAINTAIN }
    [, ...] | ALL [ PRIVILEGES ] }
    ON { [ TABLE ] table_name [, ...] | ALL TABLES IN SCHEMA schema_name [, ...] }
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Column-level Privileges
```sql
GRANT { { SELECT | INSERT | UPDATE | REFERENCES } ( column_name [, ...] )
    [, ...] | ALL [ PRIVILEGES ] ( column_name [, ...] ) }
    ON [ TABLE ] table_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Sequences
```sql
GRANT { { USAGE | SELECT | UPDATE } [, ...] | ALL [ PRIVILEGES ] }
    ON { SEQUENCE sequence_name [, ...] | ALL SEQUENCES IN SCHEMA schema_name [, ...] }
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Databases
```sql
GRANT { { CREATE | CONNECT | TEMPORARY | TEMP } [, ...] | ALL [ PRIVILEGES ] }
    ON DATABASE database_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Schemas
```sql
GRANT { { CREATE | USAGE } [, ...] | ALL [ PRIVILEGES ] }
    ON SCHEMA schema_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Functions/Procedures
```sql
GRANT { EXECUTE | ALL [ PRIVILEGES ] }
    ON { { FUNCTION | PROCEDURE | ROUTINE } routine_name
        [ ( [ [ argmode ] [ arg_name ] arg_type [, ...] ] ) ] [, ...]
        | ALL { FUNCTIONS | PROCEDURES | ROUTINES } IN SCHEMA schema_name [, ...] }
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Types
```sql
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON TYPE type_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ] [ GRANTED BY role_specification ]
```

#### Privileges on Other Objects
```sql
-- Foreign Data Wrapper
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON FOREIGN DATA WRAPPER fdw_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Foreign Server
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON FOREIGN SERVER server_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Domain
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON DOMAIN domain_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Language
GRANT { USAGE | ALL [ PRIVILEGES ] }
    ON LANGUAGE lang_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Large Object
GRANT { { SELECT | UPDATE } [, ...] | ALL [ PRIVILEGES ] }
    ON LARGE OBJECT loid [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Parameter
GRANT { { SET | ALTER SYSTEM } [, ...] | ALL [ PRIVILEGES ] }
    ON PARAMETER configuration_parameter [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]

-- Tablespace
GRANT { CREATE | ALL [ PRIVILEGES ] }
    ON TABLESPACE tablespace_name [, ...]
    TO role_specification [, ...] [ WITH GRANT OPTION ]
```

#### Role Membership
```sql
GRANT role_name [, ...]
    TO role_specification [, ...]
    [ WITH { ADMIN | INHERIT | SET } { OPTION | TRUE | FALSE } ]
    [ GRANTED BY role_specification ]

where role_specification can be:
    [ GROUP ] role_name | PUBLIC | CURRENT_ROLE | CURRENT_USER | SESSION_USER
```

### Privilege Types
| Privilege | Object Types | Description |
|-----------|--------------|-------------|
| `SELECT` | Table, Sequence, Large Object, Column | Read data |
| `INSERT` | Table, Column | Insert data |
| `UPDATE` | Table, Sequence, Large Object, Column | Modify data |
| `DELETE` | Table | Remove rows |
| `TRUNCATE` | Table | Truncate table |
| `REFERENCES` | Table, Column | Create foreign key reference |
| `TRIGGER` | Table | Create trigger |
| `MAINTAIN` | Table | Run VACUUM, ANALYZE, REINDEX, CLUSTER |
| `CREATE` | Database, Schema, Tablespace | Create objects |
| `CONNECT` | Database | Connect to database |
| `TEMPORARY/TEMP` | Database | Create temporary tables |
| `EXECUTE` | Function, Procedure, Routine | Execute function/procedure |
| `USAGE` | Schema, Sequence, Domain, Type, FDW, Server, Language, Parameter | Use object |
| `SET` | Parameter | SET parameter value |
| `ALTER SYSTEM` | Parameter | ALTER SYSTEM SET parameter |
| `ALL PRIVILEGES` | All | All available privileges for object type |

### Role Membership Options
| Option | Description |
|--------|-------------|
| `ADMIN` | Can grant membership to others (default: FALSE) |
| `INHERIT` | Inherits privileges of granted role (default: from new member) |
| `SET` | Can use SET ROLE to change to granted role (default: TRUE) |

### Key Constraints
- `PUBLIC` represents all roles (including future ones)
- `WITH GRANT OPTION`: Recipient can grant to others (cannot grant to PUBLIC)
- Owner has all privileges by default (no need to grant)
- Dropping/altering objects is not grantable (inherent in ownership)
- `ALL TABLES` includes views and foreign tables
- `ALL FUNCTIONS` includes aggregate/window functions (not procedures)
- Use `ALL ROUTINES` to include procedures

---

## REVOKE

**Purpose**: Remove access privileges

### Synopsis
```sql
REVOKE [ GRANT OPTION FOR ]
    { privileges | ALL [ PRIVILEGES ] }
    ON object_type object_name [, ...]
    FROM role_specification [, ...]
    [ GRANTED BY role_specification ]
    [ CASCADE | RESTRICT ]

REVOKE [ { ADMIN | INHERIT | SET } OPTION FOR ]
    role_name [, ...]
    FROM role_specification [, ...]
    [ GRANTED BY role_specification ]
    [ CASCADE | RESTRICT ]
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `GRANT OPTION FOR` | Remove only grant option, keep privilege |
| `CASCADE` | Automatically revoke dependent privileges |
| `RESTRICT` | Refuse if dependent privileges exist (default) |

### Key Behavior
- Revoking from PUBLIC doesn't remove direct or role-granted privileges
- User can only revoke privileges they granted directly
- Dependent privileges: chain of grants through grant options
- `CASCADE` removes entire dependency chain

---

## CREATE ROLE

**Purpose**: Define a new database role

### Synopsis
```sql
CREATE ROLE name [ [ WITH ] option [ ... ] ]

where option can be:
    SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED ] PASSWORD 'password'
    | PASSWORD NULL
    | VALID UNTIL 'timestamp'
    | IN ROLE role_name [, ...]
    | ROLE role_name [, ...]
    | ADMIN role_name [, ...]
    | SYSID uid
```

### Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Role name (63 bytes max) |
| `SUPERUSER` | Bypass all access checks (default: NOSUPERUSER) |
| `CREATEDB` | Can create databases (default: NOCREATEDB) |
| `CREATEROLE` | Can create/alter/drop other roles (default: NOCREATEROLE) |
| `INHERIT` | Inherits privileges of member roles (default: INHERIT) |
| `LOGIN` | Can log in (default: NOLOGIN; CREATE USER implies LOGIN) |
| `REPLICATION` | Can connect in replication mode (default: NOREPLICATION) |
| `BYPASSRLS` | Bypasses row-level security (default: NOBYPASSRLS) |
| `CONNECTION LIMIT` | Max concurrent connections (-1 = unlimited, default) |
| `PASSWORD` | Password (stored encrypted; ENCRYPTED keyword has no effect) |
| `VALID UNTIL` | Password expiration timestamp (not role expiration) |
| `IN ROLE` | Add new role as member of existing roles |
| `ROLE` | Add existing roles as members of new role |
| `ADMIN` | Add existing roles as admins of new role |

### Key Notes
- Roles are cluster-level (valid in all databases)
- `CREATE USER` = `CREATE ROLE` with LOGIN implied
- Passwords stored per `password_encryption` setting (SCRAM-SHA-256 default)
- MD5 password support deprecated
- Role attributes are non-inheritable
- Must have CREATEROLE privilege or be superuser

---

## ALTER ROLE

**Purpose**: Change a database role

### Synopsis
```sql
ALTER ROLE role_specification [ WITH ] option [ ... ]

where option can be:
    SUPERUSER | NOSUPERUSER
    | CREATEDB | NOCREATEDB
    | CREATEROLE | NOCREATEROLE
    | INHERIT | NOINHERIT
    | LOGIN | NOLOGIN
    | REPLICATION | NOREPLICATION
    | BYPASSRLS | NOBYPASSRLS
    | CONNECTION LIMIT connlimit
    | [ ENCRYPTED ] PASSWORD 'password'
    | PASSWORD NULL
    | VALID UNTIL 'timestamp'

ALTER ROLE name RENAME TO new_name

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    SET configuration_parameter { TO | = } { value | DEFAULT }

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    SET configuration_parameter FROM CURRENT

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    RESET configuration_parameter

ALTER ROLE { role_specification | ALL }
    [ IN DATABASE database_name ]
    RESET ALL

where role_specification can be:
    role_name | CURRENT_ROLE | CURRENT_USER | SESSION_USER
```

### Key Constraints
- Cannot change SUPERUSER property for bootstrap superuser
- Non-superusers with CREATEROLE: can only alter non-superuser/non-replication roles
- Current session user cannot be renamed
- Renaming clears MD5-encrypted passwords
- Settings take effect at login, not during SET ROLE
- `ALL` with `IN DATABASE` = `ALTER DATABASE ... SET`

---

## DROP ROLE

**Purpose**: Remove a database role

### Synopsis
```sql
DROP ROLE [ IF EXISTS ] name [, ...]
```

### Key Constraints
- Cannot drop role with dependencies (owned objects, memberships)
- Use `DROP OWNED BY` to remove owned objects first
- Use `REASSIGN OWNED` to transfer ownership first

---

## Examples

### Grant Table Privileges
```sql
-- Grant select to public
GRANT SELECT ON films TO PUBLIC;

-- Grant all privileges
GRANT ALL PRIVILEGES ON kinds TO manuel;

-- Grant with grant option
GRANT SELECT, INSERT ON films TO bob WITH GRANT OPTION;
```

### Grant Column Privileges
```sql
GRANT SELECT (name), UPDATE (name) ON employees TO analyst;
```

### Grant Role Membership
```sql
-- Grant membership
GRANT admins TO joe;

-- Grant with admin option
GRANT admins TO alice WITH ADMIN OPTION;

-- Grant with specific options
GRANT wheel TO bob WITH INHERIT TRUE, SET FALSE;
```

### Revoke Privileges
```sql
REVOKE INSERT ON films FROM PUBLIC;
REVOKE ALL PRIVILEGES ON kinds FROM manuel;
REVOKE admins FROM joe;
```

### Create Role
```sql
-- Create login role (user)
CREATE ROLE jonathan LOGIN;

-- Create role with password
CREATE USER davide WITH PASSWORD 'jw8s0F4';

-- Create role with password expiration
CREATE ROLE miriam WITH LOGIN PASSWORD 'jw8s0F4'
    VALID UNTIL '2005-01-01';

-- Create administrative role
CREATE ROLE admin WITH CREATEDB CREATEROLE;

-- Create replication role
CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'secret';
```

### Alter Role
```sql
-- Change password
ALTER ROLE davide WITH PASSWORD 'hu8jmn3';

-- Remove password
ALTER ROLE davide WITH PASSWORD NULL;

-- Set password expiration
ALTER ROLE chris VALID UNTIL 'May 4 12:00:00 2015 +1';

-- Grant privileges
ALTER ROLE miriam CREATEROLE CREATEDB;

-- Set session default
ALTER ROLE worker_bee SET maintenance_work_mem = 100000;

-- Set database-specific parameter
ALTER ROLE fred IN DATABASE devel SET client_min_messages = DEBUG;
```

---

## Key Limits and Constraints Summary

| Constraint | Limit/Value |
|------------|-------------|
| Role name length | 63 bytes max |
| Role attributes | Non-inheritable |
| Password encryption | SCRAM-SHA-256 (default), MD5 (deprecated) |
| CONNECTION LIMIT | -1 = unlimited |
| VALID UNTIL | Password expiration only |
| GRANT OPTION | Cannot grant to PUBLIC |
| ADMIN OPTION | Required to grant membership |

---

## See Also

- table-definition.md (for table ownership)
- transaction-control.md (for session settings)