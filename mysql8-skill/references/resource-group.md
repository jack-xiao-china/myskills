---
name: resource-group
description: MySQL 8.4 SQL Statements - Resource Group Management Statements (Chapter 15.7.2)
type: reference
---

# MySQL 8.4 Resource Group Management Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.7.2

## Table of Contents
- [15.7.2.1 CREATE RESOURCE GROUP](#15721-create-resource-group)
- [15.7.2.2 ALTER RESOURCE GROUP](#15722-alter-resource-group)
- [15.7.2.3 DROP RESOURCE GROUP](#15723-drop-resource-group)
- [15.7.2.4 SET RESOURCE GROUP](#15724-set-resource-group)

---

## 15.7.2.1 CREATE RESOURCE GROUP

### CREATE RESOURCE GROUP

```sql
CREATE RESOURCE GROUP group_name
    TYPE = {SYSTEM | USER}
    [VCPU [=] vcpu_spec [, vcpu_spec] ...]
    [THREAD_PRIORITY [=] N]
    [ENABLE | DISABLE];

vcpu_spec: {N | M - N}
```

**Options:**
- `group_name`: identifier of the resource group to create; must not already exist
- `TYPE` (required): `SYSTEM` for a system resource group, `USER` for a user resource group; determines the permitted `THREAD_PRIORITY` range and is immutable after creation
- `VCPU`: CPU affinity as a comma-separated list of CPU numbers or ranges
  - Omit → no CPU affinity, group can use all available CPUs
  - `N`: single CPU number (integer, 0 to number of CPUs − 1)
  - `M - N`: inclusive range, M ≤ N, both within CPU range
- `THREAD_PRIORITY`: priority for threads assigned to the group
  - Omit → default priority 0
  - Value range: −20 (highest) to 19 (lowest)
  - SYSTEM groups: must be −20 to 0
  - USER groups: must be 0 to 19
- `ENABLE | DISABLE`: initial enabled state; default ENABLE if neither specified; a disabled group cannot have threads assigned to it

**Constraints:**
- Requires the `RESOURCE_GROUP_ADMIN` privilege
- `TYPE` is required and cannot be modified after creation
- CPU number out of range or non-integer → error
- SYSTEM priority range (−20..0) and USER priority range (0..19) are disjoint so user threads never outrun system threads
- Resource group management is local to the server; statements are not written to the binary log and are not replicated
- Platform restrictions (Section 7.1.16):
  - Unavailable if the thread pool plugin is installed
  - Unavailable on macOS (no API for binding CPUs to a thread)
  - FreeBSD and Solaris: thread priorities are ignored (all threads run at priority 0); attempts to change priority produce warning 4560
  - Linux: thread priorities ignored unless the `CAP_SYS_NICE` capability is granted to mysqld
  - Windows: supported; the −20..19 range maps onto five Windows thread priority levels (Table 7.6)

**Examples:**
```sql
-- Enabled user group, single CPU, lowest priority
CREATE RESOURCE GROUP rg1
    TYPE = USER
    VCPU = 0
    THREAD_PRIORITY = 19;

-- Disabled system group, no CPU affinity, highest priority
CREATE RESOURCE GROUP rg2
    TYPE = SYSTEM
    THREAD_PRIORITY = -20
    DISABLE;

-- Equivalent VCPU specifiers
CREATE RESOURCE GROUP rg3 TYPE = USER VCPU = 0-3,9-10;
CREATE RESOURCE GROUP rg4 TYPE = USER VCPU = 0,1,2,3,9,10;
```

---

## 15.7.2.2 ALTER RESOURCE GROUP

### ALTER RESOURCE GROUP

```sql
ALTER RESOURCE GROUP group_name
    [VCPU [=] vcpu_spec [, vcpu_spec] ...]
    [THREAD_PRIORITY [=] N]
    [ENABLE | DISABLE [FORCE]];

vcpu_spec: {N | M - N}
```

**Options:**
- `group_name`: existing resource group to alter; error if it does not exist
- `VCPU`: new CPU affinity; same specifier syntax as CREATE
- `THREAD_PRIORITY`: new thread priority; same range rules as CREATE (SYSTEM −20..0, USER 0..19)
- `ENABLE | DISABLE`: change enabled state
- `FORCE` (with DISABLE only): controls behavior when the group has threads assigned
  - Without FORCE: existing threads continue running until they terminate; new threads cannot be assigned
  - With FORCE: existing threads are moved to their default group (system threads → `SYS_default`, user threads → `USR_default`)

**Constraints:**
- Requires the `RESOURCE_GROUP_ADMIN` privilege
- Only specified attributes are altered; unspecified attributes retain their current values
- The group `name` and `TYPE` are set at creation time and cannot be modified with ALTER RESOURCE GROUP
- `FORCE` is meaningful only with `DISABLE`
- Resource group management is local to the server; not written to the binary log, not replicated
- Platform restrictions on thread priority (see Section 7.1.16, and CREATE RESOURCE GROUP above) apply to THREAD_PRIORITY changes

**Examples:**
```sql
-- Alter CPU affinity
ALTER RESOURCE GROUP rg1 VCPU = 0-63;

-- Alter thread priority
ALTER RESOURCE GROUP rg2 THREAD_PRIORITY = 5;

-- Disable a group, moving any assigned threads to default groups
ALTER RESOURCE GROUP rg3 DISABLE FORCE;
```

---

## 15.7.2.3 DROP RESOURCE GROUP

### DROP RESOURCE GROUP

```sql
DROP RESOURCE GROUP group_name [FORCE];
```

**Options:**
- `group_name`: existing resource group to drop; error if it does not exist
- `FORCE`: controls behavior when the group has threads assigned
  - Without FORCE and any threads are assigned → error
  - With FORCE: existing threads are moved to their respective default group (system threads → `SYS_default`, user threads → `USR_default`)

**Constraints:**
- Requires the `RESOURCE_GROUP_ADMIN` privilege
- Without FORCE, dropping a group that still has assigned threads fails
- Resource group management is local to the server; not written to the binary log, not replicated

**Examples:**
```sql
-- Drop a group, failing if it still has threads
DROP RESOURCE GROUP rg1;

-- Drop a group and move existing threads to default groups
DROP RESOURCE GROUP rg2 FORCE;
```

---

## 15.7.2.4 SET RESOURCE GROUP

### SET RESOURCE GROUP

```sql
SET RESOURCE GROUP group_name
    [FOR thread_id [, thread_id] ...];
```

**Options:**
- `group_name`: existing resource group to assign threads to; error if it does not exist
- `FOR thread_id [, thread_id] ...`: thread IDs (from the Performance Schema `threads` table) to assign to the group
  - Without `FOR`: assigns the current session thread to the group
  - With `FOR`: assigns the named threads to the group
  - Error if any named thread ID does not exist

**Constraints:**
- Requires the `RESOURCE_GROUP_ADMIN` or `RESOURCE_GROUP_USER` privilege
- Assigning a system thread to a USER group, or a user thread to a SYSTEM group, produces a warning (not an error)
- Resource group management is local to the server; not written to the binary log, not replicated
- Alternative for single-statement assignment: the `RESOURCE_GROUP` optimizer hint (Section 10.9.3) assigns individual statements to a resource group without a SET statement

**Examples:**
```sql
-- Assign the current session thread to a group
SET RESOURCE GROUP rg1;

-- Assign the named threads to a group
SET RESOURCE GROUP rg2 FOR 14, 78, 4;
```
