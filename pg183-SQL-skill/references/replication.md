# Replication Commands Reference (PostgreSQL 18.3)

**Source**: PostgreSQL 18.3 Official Documentation - SQL Commands
**Reference**: https://www.postgresql.org/docs/18/sql-createpublication.html

---

## CREATE PUBLICATION

**Purpose**: Define a new publication for logical replication

### Synopsis
```sql
CREATE PUBLICATION name
    [ FOR ALL TABLES | FOR publication_object [, ... ] ]
    [ WITH ( publication_parameter [= value] [, ... ] ) ]

where publication_object is one of:
    TABLE table_and_columns [, ... ]
    TABLES IN SCHEMA { schema_name | CURRENT_SCHEMA } [, ... ]

and table_and_columns is:
    [ ONLY ] table_name [ * ] [ ( column_name [, ... ] ) ] [ WHERE ( expression ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the new publication (must be unique in current database) |
| `FOR TABLE` | Add listed tables to the publication; ONLY restricts to the named table, `*` explicitly includes descendants |
| `FOR ALL TABLES` | Replicate changes for all tables in the database, including future tables (superuser required) |
| `FOR TABLES IN SCHEMA` | Replicate changes for all tables in the listed schemas, including future tables (superuser required) |
| `column_name` | Column list restricts replicated columns; only named columns are replicated |
| `WHERE ( expression )` | Row filter: rows for which expression evaluates to false or NULL are not published (no effect on TRUNCATE) |
| `publish` | Comma-separated DML operations: `insert`, `update`, `delete`, `truncate` (default: all four) |
| `publish_generated_columns` | `none` (default) or `stored` — only stored generated columns can be replicated |
| `publish_via_partition_root` | When true, changes use identity/schema of the root partitioned table (default: false) |

### Key Constraints
- The invoking user must have CREATE privilege on the current database; adding a table requires ownership of that table.
- `FOR ALL TABLES` and `FOR TABLES IN SCHEMA` require the invoking user to be a superuser.
- Only persistent base tables and partitioned tables can be part of a publication; temporary, unlogged, foreign tables, materialized views, and regular views cannot.
- Specifying a column list when the publication also publishes `FOR TABLES IN SCHEMA` is not supported (and vice versa).
- Tables published with UPDATE and/or DELETE must have REPLICA IDENTITY defined; otherwise those operations are disallowed.
- A column list must include REPLICA IDENTITY columns for UPDATE/DELETE to be published; no column list restrictions apply if only INSERT is published.
- A row filter WHERE expression must contain only columns covered by REPLICA IDENTITY for UPDATE/DELETE; for INSERT, any column may be used. The expression cannot contain user-defined functions/operators/types/collations, non-immutable built-in functions, or system column references.
- `publish_generated_columns` only supports `stored` generated columns; virtual generated columns are not replicated.
- If FOR TABLE / FOR ALL TABLES / FOR TABLES IN SCHEMA are all omitted, the publication starts with an empty set of tables.
- Creating a publication does not start replication; it only defines grouping/filtering for future subscribers.
- Partitions of a partitioned table are always implicitly considered part of the publication.
- If `publish_via_partition_root = true`, TRUNCATE operations performed directly on partitions are not replicated.
- DDL operations are not published. COPY ... FROM is published as INSERT. INSERT ... ON CONFLICT publishes the resulting operation (INSERT or UPDATE). MERGE publishes an INSERT/UPDATE/DELETE per affected row.

### Examples
```sql
-- Publish all changes in two tables
CREATE PUBLICATION mypublication FOR TABLE users, departments;

-- Publish all changes from active departments (row filter)
CREATE PUBLICATION active_departments
    FOR TABLE departments WHERE (active IS TRUE);

-- Publish only INSERT operations
CREATE PUBLICATION insert_only
    FOR TABLE mydata WITH (publish = 'insert');

-- Publish selected columns only
CREATE PUBLICATION users_filtered
    FOR TABLE users (user_id, firstname);

-- Publish all tables in schemas
CREATE PUBLICATION sales_publication
    FOR TABLES IN SCHEMA marketing, sales;
```

---

## ALTER PUBLICATION

**Purpose**: Change the definition of a publication

### Synopsis
```sql
ALTER PUBLICATION name ADD publication_object [, ...]
ALTER PUBLICATION name SET publication_object [, ...]
ALTER PUBLICATION name DROP publication_drop_object [, ...]
ALTER PUBLICATION name SET ( publication_parameter [= value] [, ... ] )
ALTER PUBLICATION name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER PUBLICATION name RENAME TO new_name

where publication_object is one of:
    TABLE table_and_columns [, ... ]
    TABLES IN SCHEMA { schema_name | CURRENT_SCHEMA } [, ... ]

and publication_drop_object is one of:
    TABLE [ ONLY ] table_name [ * ] [, ... ]
    TABLES IN SCHEMA { schema_name | CURRENT_SCHEMA } [, ... ]

and table_and_columns is:
    [ ONLY ] table_name [ * ] [ ( column_name [, ... ] ) ] [ WHERE ( expression ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of an existing publication to alter |
| `ADD` | Add tables/schemas to the publication |
| `SET` | Replace the entire list of tables/schemas in the publication with the specified list |
| `DROP` | Remove tables/schemas from the publication (DROP TABLES IN SCHEMA does not remove tables added via FOR TABLE / ADD TABLE) |
| `SET ( ... )` | Alter publication parameters originally set by CREATE PUBLICATION |
| `new_owner` | New owner of the publication (must have CREATE privilege on the database; for FOR ALL TABLES / FOR TABLES IN SCHEMA must be a superuser) |
| `new_name` | New name for the publication |

### Key Constraints
- You must own the publication to use ALTER PUBLICATION. Adding a table additionally requires owning that table.
- `ADD TABLES IN SCHEMA` and `SET TABLES IN SCHEMA` require the invoking user to be a superuser.
- Adding tables/schemas to a publication that is already subscribed requires `ALTER SUBSCRIPTION ... REFRESH PUBLICATION` on the subscriber side to become effective.
- Adding/setting any schema when the publication also publishes a table with a column list (and vice versa) is not supported.
- A subscription having several publications in which the same table has different column lists is not supported.
- Caution: altering `publish_via_partition_root` can lead to data loss or duplication at the subscriber when a partition root table is the replication target. Avoid by refraining from modifying partition leaf tables until `ALTER SUBSCRIPTION ... REFRESH PUBLICATION` is executed with `copy_data = off`.

### Examples
```sql
-- Publish only updates and deletes
ALTER PUBLICATION noinsert SET (publish = 'update, delete');

-- Add tables with a column list
ALTER PUBLICATION mypublication
    ADD TABLE users (user_id, firstname), departments;

-- Change the set of published columns
ALTER PUBLICATION mypublication
    SET TABLE users (user_id, firstname, lastname), TABLE departments;

-- Add schemas
ALTER PUBLICATION sales_publication
    ADD TABLES IN SCHEMA marketing, sales;
```

---

## DROP PUBLICATION

**Purpose**: Remove an existing publication

### Synopsis
```sql
DROP PUBLICATION [ IF EXISTS ] name [, ...] [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the publication does not exist; a notice is issued |
| `name` | Name of an existing publication |
| `CASCADE` | No effect (no dependencies on publications) |
| `RESTRICT` | No effect (default) |

### Key Constraints
- A publication can only be dropped by its owner or a superuser.
- CASCADE / RESTRICT have no effect because there are no dependencies on publications.

### Examples
```sql
-- Drop a single publication
DROP PUBLICATION mypublication;

-- Drop multiple publications, tolerate missing
DROP PUBLICATION IF EXISTS pub_a, pub_b;
```

---

## CREATE SUBSCRIPTION

**Purpose**: Define a new logical-replication subscription

### Synopsis
```sql
CREATE SUBSCRIPTION subscription_name
    CONNECTION 'conninfo'
    PUBLICATION publication_name [, ...]
    [ WITH ( subscription_parameter [= value] [, ... ] ) ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `subscription_name` | Name of the new subscription (must be unique in current database) |
| `CONNECTION 'conninfo'` | libpq connection string to the publisher database |
| `PUBLICATION publication_name` | Publications on the publisher to subscribe to (non-existent publications are allowed, to be added later) |
| `connect` | Whether to connect to the publisher at all (default: true). Setting false forces create_slot, enabled, copy_data to false |
| `create_slot` | Whether to create the replication slot on the publisher (default: true) |
| `enabled` | Whether the subscription should actively replicate (default: true) |
| `slot_name` | Name of the publisher's replication slot (default: subscription name); `NONE` means no slot |
| `binary` | Request publisher to send data in binary format (default: false) — stricter type matching than text |
| `copy_data` | Copy pre-existing data in the publications when replication starts (default: true) |
| `streaming` | `parallel` (default), `on`, or `off` — streaming of in-progress transactions |
| `synchronous_commit` | Overrides synchronous_commit for the apply worker (default: off) |
| `two_phase` | Enable two-phase commit for prepared transactions (default: false) |
| `disable_on_error` | Auto-disable subscription on replication errors (default: false) |
| `password_required` | Require password authentication for publisher connections (default: true; only superuser can set false) |
| `run_as_owner` | Perform all replication actions as subscription owner (default: false — actions run as table owner) |
| `origin` | `none` (only no-origin changes) or `any` (default — all changes) |
| `failover` | Enable slot sync to standbys for failover (default: false) |

### Key Constraints
- The user that creates the subscription becomes the subscription owner. Requires privileges of the `pg_create_subscription` role plus CREATE privilege on the current database.
- When a replication slot is created (default behavior), CREATE SUBSCRIPTION cannot be executed inside a transaction block.
- The command normally creates a replication slot on the publisher; a logical replication worker starts at commit unless the subscription is initially disabled.
- **Binary mode is stricter than text mode**: binary format is very data type specific — e.g., it will not allow copying from a `smallint` column to an `integer` column, even though that works in text format. Initial table synchronization in binary mode requires all data types to have binary send/receive functions; otherwise synchronization fails.
- **Column matching**: columns are matched by name; column order may differ between publisher and subscriber. In text mode, type compatibility via textual assignment cast is sufficient (e.g., `int` → `bigint`). Binary mode requires stricter type compatibility.
- Creating a subscription that connects to the same database cluster will hang if the replication slot is created in the same command; create the slot separately (`pg_create_logical_replication_slot`) and use `create_slot = false`.
- Subscriptions having several publications in which the same table has different column lists are not supported.
- If publications contain WHERE clauses, a row is published if any of the expressions (for that operation) are satisfied; a publication with no WHERE clause, or `FOR ALL TABLES` / `FOR TABLES IN SCHEMA`, always publishes rows regardless of other expressions.
- The subscription apply process runs with `session_replication_role = replica`; by default triggers and rules do not fire on the subscriber.
- When `run_as_owner = false` (default), the apply worker switches to the table owner for each operation; the subscription owner must be able to SET ROLE to each table owner. With `run_as_owner = true`, all operations run as the subscription owner (less secure — table owners can execute arbitrary code via triggers).

### RLS Interaction (sqlancer relevance)
- **Subscriber side**: Logical replication operations are performed with the privileges of the subscription owner. If row-level security (RLS) is enabled on a target table and the subscription owner is subject to RLS, a replication conflict is raised — **regardless of whether any policy would ordinarily reject the INSERT, UPDATE, DELETE, or TRUNCATE being replicated**. The mere fact that RLS is active on the target table for the subscription owner triggers a conflict. (This restriction may be lifted in a future PostgreSQL version.)
- **Publisher side**: If the replication connection role lacks SUPERUSER and BYPASSRLS, publisher row security policies can execute on the publisher. To prevent untrusted table owners from injecting policies, include `options=-c row_security=off` in the connection string; a later-added policy will then halt replication rather than execute.
- This is a key false-positive/true-positive surface for sqlancer RLS-oracle testing: a non-superuser subscription owner with RLS enabled on a replicated table will always produce replication conflicts, independent of the actual policy outcome.

### Examples
```sql
-- Subscribe to two publications and start replicating immediately
CREATE SUBSCRIPTION mysub
    CONNECTION 'host=192.168.1.50 port=5432 user=foo dbname=foodb'
    PUBLICATION mypublication, insert_only;

-- Create disabled subscription, enable later
CREATE SUBSCRIPTION mysub
    CONNECTION 'host=192.168.1.50 port=5432 user=foo dbname=foodb'
    PUBLICATION insert_only
    WITH (enabled = false);

-- Binary replication, no initial copy
CREATE SUBSCRIPTION mysub_bin
    CONNECTION 'host=192.168.1.50 port=5432 user=foo dbname=foodb'
    PUBLICATION mypublication
    WITH (binary = true, copy_data = false);
```

---

## ALTER SUBSCRIPTION

**Purpose**: Change the definition of a subscription

### Synopsis
```sql
ALTER SUBSCRIPTION name CONNECTION 'conninfo'
ALTER SUBSCRIPTION name SET PUBLICATION publication_name [, ...] [ WITH ( publication_option [= value] [, ... ] ) ]
ALTER SUBSCRIPTION name ADD PUBLICATION publication_name [, ...] [ WITH ( publication_option [= value] [, ... ] ) ]
ALTER SUBSCRIPTION name DROP PUBLICATION publication_name [, ...] [ WITH ( publication_option [= value] [, ... ] ) ]
ALTER SUBSCRIPTION name REFRESH PUBLICATION [ WITH ( refresh_option [= value] [, ... ] ) ]
ALTER SUBSCRIPTION name ENABLE
ALTER SUBSCRIPTION name DISABLE
ALTER SUBSCRIPTION name SET ( subscription_parameter [= value] [, ... ] )
ALTER SUBSCRIPTION name SKIP ( skip_option = value )
ALTER SUBSCRIPTION name OWNER TO { new_owner | CURRENT_ROLE | CURRENT_USER | SESSION_USER }
ALTER SUBSCRIPTION name RENAME TO new_name
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `name` | Name of the subscription to alter |
| `CONNECTION 'conninfo'` | Replace the connection string originally set by CREATE SUBSCRIPTION |
| `SET PUBLICATION` | Replace the entire list of subscribed publications |
| `ADD PUBLICATION` | Add publications to the list |
| `DROP PUBLICATION` | Remove publications from the list |
| `REFRESH PUBLICATION` | Fetch missing table information from publisher; starts replication of tables added since CREATE SUBSCRIPTION / last REFRESH |
| `ENABLE` / `DISABLE` | Enable (starts apply worker at txn end) or disable (stops apply worker at txn end) the subscription |
| `SET ( ... )` | Alter subscription parameters: slot_name, synchronous_commit, binary, streaming, disable_on_error, password_required, run_as_owner, origin, failover, two_phase |
| `SKIP ( lsn = value )` | Skip all changes of the remote transaction whose finish LSN matches |
| `new_owner` / `new_name` | New owner / new name for the subscription |

### Publication/Refresh Options
| Option | Description |
|--------|-------------|
| `refresh` (publication_option) | When false, do not try to refresh table info (default: true); REFRESH PUBLICATION must then be run separately |
| `copy_data` (refresh_option) | Whether to copy pre-existing data for newly subscribed tables (default: true) |

### Key Constraints
- You must own the subscription to use ALTER SUBSCRIPTION. Renaming or altering owner requires CREATE permission on the database; altering owner requires ability to SET ROLE to the new owner.
- If the subscription has `password_required = false`, only superusers can modify it.
- The following cannot be executed inside a transaction block: `REFRESH PUBLICATION`, `{SET|ADD|DROP} PUBLICATION` with refresh option true, `SET (failover = true|false)`, and `SET (two_phase = false)`.
- `REFRESH PUBLICATION` and `{SET|ADD|DROP} PUBLICATION` with refresh = true also cannot be executed when two-phase commit is enabled, unless `copy_data = false`.
- The `failover` and `two_phase` parameters can only be altered when the subscription is disabled.
- When altering `slot_name`, ensure the named slot's `failover` and `two_phase` properties match the subscription's parameters; otherwise publisher-side behavior may diverge.
- Only a superuser can set `password_required = false`.
- Refreshing removes relations no longer part of the publication and removes table synchronization slots; if the remote is unreachable, the operation errors and the user must retry or disassociate the slot (`ALTER SUBSCRIPTION ... SET (slot_name = NONE)`).
- SKIP has no effect on transactions already prepared by enabling two_phase on the subscriber. The LSN is cleared after the worker successfully skips or finishes the transaction.

### Examples
```sql
-- Change the subscribed publication
ALTER SUBSCRIPTION mysub SET PUBLICATION insert_only;

-- Disable (stop) the subscription
ALTER SUBSCRIPTION mysub DISABLE;

-- Refresh publication without copying data
ALTER SUBSCRIPTION mysub REFRESH PUBLICATION WITH (copy_data = false);

-- Skip a conflicting transaction by finish LSN
ALTER SUBSCRIPTION mysub SKIP (lsn = '0/14C0378');
```

---

## DROP SUBSCRIPTION

**Purpose**: Remove a subscription from the database cluster

### Synopsis
```sql
DROP SUBSCRIPTION [ IF EXISTS ] name [ CASCADE | RESTRICT ]
```

### Key Parameters
| Parameter | Description |
|-----------|-------------|
| `IF EXISTS` | Do not throw an error if the subscription does not exist; a notice is issued |
| `name` | Name of the subscription to drop |
| `CASCADE` | No effect (no dependencies on subscriptions) |
| `RESTRICT` | No effect (default) |

### Key Constraints
- The user must be the owner of the subscription.
- If the subscription is associated with a replication slot (the normal state), DROP SUBSCRIPTION **cannot be executed inside a transaction block**. Use ALTER SUBSCRIPTION to unset the slot first if you must drop inside a transaction.
- When dropping a subscription associated with a remote replication slot, DROP SUBSCRIPTION connects to the remote host and tries to drop the replication slot (and any remaining table synchronization slots). If this fails (remote unreachable, slot cannot be dropped, or slot never existed), the command fails.
- Recovery procedure when remote slot drop fails: (1) `ALTER SUBSCRIPTION ... DISABLE`; (2) `ALTER SUBSCRIPTION ... SET (slot_name = NONE)`; (3) then `DROP SUBSCRIPTION` no longer touches the remote. Any remaining remote slot(s) must be dropped manually to avoid unbounded WAL retention.
- CASCADE / RESTRICT have no effect because there are no dependencies on subscriptions.

### Examples
```sql
-- Drop a subscription (slot auto-dropped on remote)
DROP SUBSCRIPTION mysub;

-- Tolerate missing subscription
DROP SUBSCRIPTION IF EXISTS mysub;

-- Safe drop when remote is unreachable
ALTER SUBSCRIPTION mysub DISABLE;
ALTER SUBSCRIPTION mysub SET (slot_name = NONE);
DROP SUBSCRIPTION mysub;
```

---

## Cross-Cutting Constraints (Logical Replication)

| Area | Constraint |
|------|-----------|
| Schema/DDL | DDL is not replicated; schemas must be kept in sync manually (no need to be absolutely identical) |
| Sequences | Sequence data is not replicated; serial/identity values are replicated as table data only |
| TRUNCATE | Supported, but subscriber truncates the same table group as the publisher (minus non-subscribed tables); FK-linked tables across subscriptions can cause failure |
| Relation types | Only tables (including partitioned tables) can be replicated; views, materialized views, foreign tables error |
| Triggers | Apply process runs with `session_replication_role = replica`; triggers/rules do not fire by default on subscriber (enable via `ALTER TABLE ... ENABLE TRIGGER`); only row triggers fire, not statement triggers |
| Initial sync | Initial table synchronization is like COPY; fires both row and statement triggers for INSERT; the `publish` parameter is NOT applied during initial copy |
| Large objects | Not replicated |
| Type compatibility | Text mode: assignment-cast compatibility suffices (e.g. int → bigint); Binary mode: stricter, requires binary send/receive functions, no cross-type promotion |
| Column matching | By name (order may differ) |
| RLS (subscriber) | RLS enabled on target table + subscription owner subject to RLS → replication conflict regardless of policy outcome |
| RLS (publisher) | Replication role without BYPASSRLS may execute publisher RLS policies; use `options=-c row_security=off` to halt rather than execute |

## See Also

- CREATE PUBLICATION, ALTER PUBLICATION, DROP PUBLICATION
- CREATE SUBSCRIPTION, ALTER SUBSCRIPTION, DROP SUBSCRIPTION
- Section 29.1 (Publications), Section 29.2 (Subscriptions), Section 29.7 (Replication Conflicts), Section 29.11 (Security)
- pg_subscription, pg_publication, pg_subscription_rel system catalogs
- `../testing/domains/logical-replication.md` (RLS×replication conflict, streaming, column mapping equivalence classes)
