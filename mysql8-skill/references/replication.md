---
name: replication
description: MySQL 8.4 Replication - Binary Log, GTID, Master-Slave Replication, Group Replication
type: reference
---

# MySQL 8.4 Replication Reference

## Table of Contents
- [19.1 Binary Log](#19-1-binary-log)
- [19.2 GTID-Based Replication](#19-2-gtid-based-replication)
- [19.3 Replication Configuration](#19-3-replication-configuration)
- [19.4 Replication Statements](#19-4-replication-statements)
- [20.1 Group Replication](#20-1-group-replication)
- [20.2 Group Replication Configuration](#20-2-group-replication-configuration)

---

## 19.1 Binary Log

### Purpose

- Records all data changes for replication
- Used for point-in-time recovery
- Statement-based, row-based, or mixed format

### Binary Log Formats

| Format | Description |
|--------|-------------|
| STATEMENT | Logs SQL statements |
| ROW | Logs actual row changes |
| MIXED | Statement by default, row when needed |

**Configuration:**
```ini
log_bin = ON  -- Enable binary logging
binlog_format = ROW  -- Recommended for reliability
```

### Binary Log Files

- Sequential numbering: binlog.000001, binlog.000002, ...
- Index file: binlog.index
- Rotation: when reaches `max_binlog_size` or FLUSH LOGS

**Commands:**
```sql
SHOW BINARY LOGS;  -- List binary log files
SHOW BINLOG EVENTS IN 'binlog.000001';  -- Show events
PURGE BINARY LOGS BEFORE '2024-01-01';  -- Delete old logs
PURGE BINARY LOGS TO 'binlog.000010';
```

### Binary Log Options

| Option | Description |
|--------|-------------|
| log_bin | Enable binary logging |
| binlog_format | Logging format |
| max_binlog_size | Maximum log file size (default 1GB) |
| binlog_cache_size | Transaction cache size |
| binlog_stmt_cache_size | Statement cache size |
| binlog_expire_logs_seconds | Auto-delete old logs (seconds) |
| sync_binlog | Sync frequency (1 = safest) |

---

## 19.2 GTID-Based Replication

### GTID Concept

**Global Transaction Identifier (GTID):**
- Unique identifier for each transaction
- Format: `source_id:transaction_number`
- Example: `3E11FA47-71CA-11E1-9E33-C80AA9429562:1-5`

**Benefits:**
- Easy failover and topology change
- No need to track log positions
- Automatic skip of duplicate transactions

### GTID Configuration

**Source Server:**
```ini
gtid_mode = ON
enforce_gtid_consistency = ON
log_bin = ON
```

**Replica Server:**
```ini
gtid_mode = ON
enforce_gtid_consistency = ON
log_bin = ON
relay_log_recovery = ON
```

### GTID Mode Options

| Value | Description |
|-------|-------------|
| OFF | No GTIDs |
| OFF_PERMISSIVE | New transactions anonymous, GTID transactions allowed |
| ON_PERMISSIVE | New transactions GTID, anonymous allowed |
| ON | All transactions must have GTID |

### GTID Functions

| Function | Description |
|----------|-------------|
| GTID_SUBSET(set1, set2) | Check if set1 ⊆ set2 |
| GTID_SUBTRACT(set1, set2) | Set1 - Set2 |
| GTID_CONCAT(set1, set2) | Combine GTID sets |
| WAIT_FOR_EXECUTED_GTID_SET(set) | Wait for GTID execution |
| GTID_SET_EQUAL(set1, set2) | Compare sets |

---

## 19.3 Replication Configuration

### Setting Up Replication

**1. Configure Source:**
```ini
[mysqld]
log_bin = ON
binlog_format = ROW
server_id = 1
gtid_mode = ON  -- If using GTID
enforce_gtid_consistency = ON
```

**2. Create Replication User:**
```sql
CREATE USER 'repl'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
-- MySQL 8.0+: Use REPLICATION SLAVE renamed
```

**3. Configure Replica:**
```ini
[mysqld]
server_id = 2
relay_log = relay_log
read_only = ON
super_read_only = ON  -- Block super users too
```

**4. Start Replication:**
```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'source_host',
    SOURCE_USER = 'repl',
    SOURCE_PASSWORD = 'password',
    SOURCE_AUTO_POSITION = 1;  -- For GTID

START REPLICA;
```

### Replication Modes

**Asynchronous Replication:**
- Default mode
- Source doesn't wait for replica acknowledgment
- Risk of data loss on source crash

**Semisynchronous Replication:**
- Source waits for at least one replica acknowledgment
- Better data safety, slight latency

```sql
-- Install plugin
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
INSTALL PLUGIN rpl_semi_sync_slave SONAME 'semisync_slave.so';

-- Configure
SET GLOBAL rpl_semi_sync_master_enabled = 1;
SET GLOBAL rpl_semi_sync_slave_enabled = 1;
```

### Multi-Source Replication

- One replica can receive from multiple sources
- Each source requires separate replication channel

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'source1',
    FOR CHANNEL 'channel1';

CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'source2',
    FOR CHANNEL 'channel2';

START REPLICA FOR CHANNEL 'channel1';
START REPLICA FOR CHANNEL 'channel2';
```

---

## 19.4 Replication Statements

### CHANGE REPLICATION SOURCE TO

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'host',
    SOURCE_USER = 'user',
    SOURCE_PASSWORD = 'password',
    SOURCE_PORT = 3306,
    SOURCE_LOG_FILE = 'binlog.000001',  -- For position-based
    SOURCE_LOG_POS = 4,
    SOURCE_AUTO_POSITION = 1,  -- For GTID
    RELAY_LOG_FILE = 'relay.000001',
    RELAY_LOG_POS = 4,
    SOURCE_SSL = 1,
    SOURCE_SSL_CA = 'ca.pem',
    SOURCE_SSL_CERT = 'cert.pem',
    SOURCE_SSL_KEY = 'key.pem',
    SOURCE_CONNECT_RETRY = 10,
    SOURCE_RETRY_COUNT = 100,
    SOURCE_DELAY = 0,  -- Delayed replication
    GET_SOURCE_PUBLIC_KEY = 1,
    SOURCE_PUBLIC_KEY_PATH = 'key.pub',
    IGNORE_SERVER_IDS = (1, 2),
    FOR CHANNEL 'channel_name';
```

### START REPLICA

```sql
START REPLICA;  -- Start all threads
START REPLICA SQL_THREAD;  -- Start SQL thread only
START REPLICA IO_THREAD;  -- Start I/O thread only
START REPLICA FOR CHANNEL 'channel';
START REPLICA UNTIL SOURCE_LOG_FILE = 'file', SOURCE_LOG_POS = pos;
START REPLICA UNTIL SQL_BEFORE_GTIDS = 'gtid_set';
START REPLICA UNTIL SQL_AFTER_GTIDS = 'gtid_set';
```

### STOP REPLICA

```sql
STOP REPLICA;
STOP REPLICA SQL_THREAD;
STOP REPLICA IO_THREAD;
STOP REPLICA FOR CHANNEL 'channel';
```

### SHOW REPLICA STATUS

```sql
SHOW REPLICA STATUS;  -- For default channel
SHOW REPLICA STATUS FOR CHANNEL 'channel';
```

**Key Fields:**
- Replica_IO_State: I/O thread state
- Source_Log_File, Read_Source_Log_Pos: Current position
- Relay_Log_File, Relay_Log_Pos: Relay log position
- Exec_Source_Log_Pos: Last executed position
- Replica_IO_Running, Replica_SQL_Running: Thread status
- Last_Error: Last error message
- Seconds_Behind_Source: Replication lag
- Retrieved_Gtid_Set, Executed_Gtid_Set: GTID status

### RESET REPLICA

```sql
RESET REPLICA;  -- Clear replication configuration
RESET REPLICA ALL;  -- Also delete replication metadata
RESET REPLICA FOR CHANNEL 'channel';
```

### Other Statements

```sql
-- Source server
SHOW BINARY LOG STATUS;  -- Show current position
RESET BINARY LOGS AND GTIDS;  -- Reset logs and GTIDs

-- Purge logs
PURGE BINARY LOGS TO 'binlog.000010';
PURGE BINARY LOGS BEFORE '2024-01-01 00:00:00';
```

---

## 20.1 Group Replication

### Overview

- Multi-master replication
- Automatic failover
- Strong consistency within group
- Built-in conflict detection

### Requirements

- InnoDB tables only
- Primary key on all tables
- GTIDs enabled
- Binary log in ROW format

### Group Modes

**Single-Primary Mode:**
- One primary handles writes
- Others are secondaries (read-only)
- Automatic primary election on failure

**Multi-Primary Mode:**
- All members can write
- Conflict detection handles concurrent writes
- Higher throughput, more complex

### Group Replication Features

- Automatic member addition/removal
- View change events for membership
- Distributed recovery for new members
- XCom consensus for coordination
- Certifier for conflict detection

---

## 20.2 Group Replication Configuration

### Required Configuration

```ini
[mysqld]
# Server identification
server_id = 1
gtid_mode = ON
enforce_gtid_consistency = ON

# Binary logging
log_bin = ON
binlog_format = ROW
binlog_checksum = NONE  -- Required for Group Replication
master_info_repository = TABLE
relay_log_info_repository = TABLE

# Transaction writeset
transaction_write_set_extraction = XXHASH64

# Group Replication plugin
plugin_load_add = 'group_replication.so'
group_replication_group_name = "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
group_replication_start_on_boot = OFF  -- Manual start initially
group_replication_local_address = "host:33061"
group_replication_group_seeds = "host1:33061,host2:33061,host3:33061"
group_replication_bootstrap_group = OFF
```

### Starting Group Replication

**Bootstrap First Member:**
```sql
SET GLOBAL group_replication_bootstrap_group = ON;
START GROUP_REPLICATION;
SET GLOBAL group_replication_bootstrap_group = OFF;
```

**Add Other Members:**
```sql
START GROUP_REPLICATION;
```

### Group Replication Options

| Option | Description |
|--------|-------------|
| group_replication_group_name | UUID for the group |
| group_replication_local_address | Local communication address |
| group_replication_group_seeds | Seed members for joining |
| group_replication_bootstrap_group | Bootstrap the group |
| group_replication_single_primary_mode | Single vs multi-primary |
| group_replication_enforce_update_everywhere_checks | For multi-primary |
| group_replication_member_weight | Primary election priority |
| group_replication_communication_stack | Communication stack (XCom) |

### Monitoring Group Replication

**Performance Schema Tables:**
- `replication_group_members`: Member status
- `replication_group_member_stats`: Member statistics
- `replication_applier_configuration`: Applier config
- `replication_applier_status`: Applier status

**SQL Statements:**
```sql
SELECT * FROM performance_schema.replication_group_members;
SELECT * FROM performance_schema.replication_group_member_stats;

-- Member status
SHOW STATUS LIKE 'group_replication%';
```

### Group Replication UDFs

```sql
-- Get group member IDs
SELECT group_replication_get_group_name();
SELECT group_replication_get_write_concurrency();

-- Set options
SELECT group_replication_set_as_primary(member_id);  -- Change primary
SELECT group_replication_switch_to_single_primary_mode();
SELECT group_replication_switch_to_multi_primary_mode();
SELECT group_replication_set_write_concurrency(n);
```