---
name: replication-statements
description: MySQL 8.4 Replication Statements - SQL syntax for controlling source servers, replica servers, and group replication (Chapter 15.4)
type: reference
---

# MySQL 8.4 Replication Statements Reference

**Source**: MySQL 8.4 Reference Manual Chapter 15.4

This reference covers the concrete SQL statement syntax for controlling replication.
For replication concepts (binary log, GTID model, configuration, group replication
overview), see `replication.md`. The statements here focus on syntax, options,
constraints, and 8.4 terminology.

## Terminology Note (MySQL 8.4)

MySQL 8.0.26+ deprecated and 8.4 removed the old `MASTER`/`SLAVE` terminology in
replication statements. Use the `SOURCE`/`REPLICA` forms:

| Old (removed)                 | Current (8.4)                  |
|-------------------------------|--------------------------------|
| `CHANGE MASTER TO`            | `CHANGE REPLICATION SOURCE TO` |
| `RESET SLAVE`                 | `RESET REPLICA`                |
| `START SLAVE`                 | `START REPLICA`                |
| `STOP SLAVE`                  | `STOP REPLICA`                 |
| `RESET MASTER`                | `RESET BINARY LOGS AND GTIDS`  |
| `SHOW MASTER STATUS`          | `SHOW BINARY LOG STATUS`       |
| `MASTER_LOG_FILE/POS`         | `SOURCE_LOG_FILE/POS`          |
| `MASTER_AUTO_POSITION`        | `SOURCE_AUTO_POSITION`         |
| `MASTER_HOST/PORT/USER/PASSWORD` | `SOURCE_HOST/PORT/USER/PASSWORD` |
| `MASTER_CONNECT_RETRY`        | `SOURCE_CONNECT_RETRY`         |
| `MASTER_DELAY`                | `SOURCE_DELAY`                 |
| `MASTER_SSL*`                 | `SOURCE_SSL*`                  |
| `MASTER_TLS_VERSION`          | `SOURCE_TLS_VERSION`           |
| `MASTER_PUBLIC_KEY_PATH`      | `SOURCE_PUBLIC_KEY_PATH`       |
| `GET_MASTER_PUBLIC_KEY`       | `GET_SOURCE_PUBLIC_KEY`        |

The old statement names are no longer accepted in 8.4.

---

## 15.4.1 SQL Statements for Controlling Source Servers

### PURGE BINARY LOGS

```sql
PURGE BINARY LOGS {
    TO 'log_name'
  | BEFORE datetime_expr
}
```

**Options:**
- `TO 'log_name'` — Delete all binary log files listed in the index file *before* the named file. The named file becomes the first entry in the index.
- `BEFORE datetime_expr` — Delete all binary log files created before the given datetime. `datetime_expr` must evaluate to a `DATETIME` value (`'YYYY-MM-DD hh:mm:ss'`).

**Constraints:**
- Requires the `BINLOG_ADMIN` privilege.
- No effect if the server was not started with `--log-bin`.
- Safe to run while replicas are replicating: a log file currently being read by a connected replica is *not* deleted, nor are any later files; a warning is issued.
- If a replica is *not* connected and you purge a log it has not yet read, that replica cannot resume after reconnecting.
- Cannot be issued while `LOCK INSTANCE FOR BACKUP` is in effect.
- Fails with an error if files listed in the `.index` file were already removed by external means (e.g. `rm`); fix by editing the `.index` text file manually.
- Binary log files are also auto-removed after `binlog_expire_logs_seconds` (default 30 days).

**Examples:**
```sql
PURGE BINARY LOGS TO 'mysql-bin.010';
PURGE BINARY LOGS BEFORE '2019-04-02 22:46:26';
```

---

### RESET BINARY LOGS AND GTIDS

```sql
RESET BINARY LOGS AND GTIDS [TO binary_log_file_index_number]
```

> Replaces the old `RESET MASTER` statement, which is no longer supported.

**Options:**
- `TO N` — After reset, the new binary log file starts from index `N` instead of `1`.

**Behavior:**
- With binary logging enabled: deletes all existing binary log files, resets the index file, and creates a new empty binary log file. Without the `TO` clause, the new file starts at `.000001`.
- With `gtid_mode = ON`: resets GTID execution history — sets `gtid_purged` to `''`, sets the global (not session) `gtid_executed` to `''`, and clears `mysql.gtid_executed`.
- This is the method to reset the GTID execution history even on a replica where binary logging is disabled; `RESET REPLICA` has no effect on GTID history.

**Constraints:**
- Requires the `RELOAD` privilege.
- Use with caution: data and GTID history are lost.
- Not intended for use while any replicas are running — behavior in that case is undefined (and unsupported). Use `PURGE BINARY LOGS` for online log cleanup.
- Differs from `PURGE BINARY LOGS`: RESET removes *all* binary log files and resets numbering; PURGE preserves numbering and is safe during replication.
- If an out-of-range `TO` value is entered and not corrected, the server cannot be restarted. Correct by issuing another `RESET BINARY LOGS AND GTIDS` with or without `TO`.

**Example:**
```sql
RESET BINARY LOGS AND GTIDS TO 1234;
-- SHOW BINARY LOGS; now shows source-bin.001234 as the only file.
```

---

### SET sql_log_bin

```sql
SET sql_log_bin = {OFF | ON};
```

Controls whether the current session logs to the binary log (assuming `log_bin` is enabled at the server level). Default is `ON`.

**Use case:**
- Set to `OFF` for a session to temporarily disable binary logging for changes you do not want replicated (e.g. bulk maintenance).

**Constraints:**
- Setting the session value is a restricted operation; the session user must have privileges sufficient to set restricted session variables.
- Cannot be set within a transaction or subquery.
- With GTIDs in use, setting to `OFF` prevents new GTIDs from being assigned to the session's transactions. Those transactions are effectively lost from the GTID sequence — GTIDs written after re-enabling do not account for them.
- `mysqldump` emits `SET @@SESSION.sql_log_bin=0` in dump files from GTID-enabled servers so that the original GTIDs are preserved on reload.

**Example:**
```sql
SET sql_log_bin = OFF;
-- ... local maintenance that should not be replicated ...
SET sql_log_bin = ON;
```

---

## 15.4.2 SQL Statements for Controlling Replica Servers

### CHANGE REPLICATION FILTER

```sql
CHANGE REPLICATION FILTER filter[, filter] [, ...]
    [FOR CHANNEL channel]

filter: {
    REPLICATE_DO_DB = (db_list)
  | REPLICATE_IGNORE_DB = (db_list)
  | REPLICATE_DO_TABLE = (tbl_list)
  | REPLICATE_IGNORE_TABLE = (tbl_list)
  | REPLICATE_WILD_DO_TABLE = (wild_tbl_list)
  | REPLICATE_WILD_IGNORE_TABLE = (wild_tbl_list)
  | REPLICATE_REWRITE_DB = (db_pair_list)
}

db_list:        db_name[, db_name] ...
tbl_list:       db_name.table_name[, db_name.table_name] ...
wild_tbl_list:  'db_pattern.table_pattern'[, 'db_pattern.table_pattern'] ...
db_pair_list:   (db_pair)[, (db_pair)] ...
db_pair:        from_db, to_db
```

**Filter options (each maps to a `--replicate-*` server option):**
- `REPLICATE_DO_DB` — Include updates based on database name (`--replicate-do-db`).
- `REPLICATE_IGNORE_DB` — Exclude updates based on database name (`--replicate-ignore-db`).
- `REPLICATE_DO_TABLE` — Include updates based on table name (`--replicate-do-table`).
- `REPLICATE_IGNORE_TABLE` — Exclude updates based on table name (`--replicate-ignore-table`).
- `REPLICATE_WILD_DO_TABLE` — Include by wildcard pattern (`--replicate-wild-do-table`).
- `REPLICATE_WILD_IGNORE_TABLE` — Exclude by wildcard pattern (`--replicate-wild-ignore-table`).
- `REPLICATE_REWRITE_DB` — Substitute database name on replica (`--replicate-rewrite-db`).

**Constraints:**
- Requires the `REPLICATION_SLAVE_ADMIN` privilege (or the deprecated `SUPER`).
- Effects are *not* persistent: filters set this way are lost on replica restart (unlike `--replicate-*` options).
- Does not require a server restart, but the replication SQL thread must be stopped first (`STOP REPLICA SQL_THREAD`) and restarted after (`START REPLICA SQL_THREAD`).
- `FOR CHANNEL channel` makes the filter channel-specific (multi-source replicas). Filters without a channel clause are *global* and apply to all channels.
- Global replication filters cannot be set on a Group Replication server (would break group consistency). Channel-specific filters can be set on channels not directly involved with Group Replication, but never on `group_replication_applier` or `group_replication_recovery`.
- If the same filter type is specified multiple times in one statement, only the last one is used (this differs from `--replicate-*` options, which create multiple rules).
- Setting a filter to an empty list, e.g. `REPLICATE_DO_DB = ()`, removes all existing rules of that type (and does not restore startup-time rules).
- `RESET REPLICA ALL` removes channel-specific filters on deleted channels.
- The exact effect of `REPLICATE_DO_DB`/`REPLICATE_IGNORE_DB` depends on whether statement-based or row-based replication is in effect.

**Examples:**
```sql
-- Multiple filters in one statement
CHANGE REPLICATION FILTER
    REPLICATE_DO_DB = (d1), REPLICATE_IGNORE_DB = (d2);

-- Channel-specific filter
CHANGE REPLICATION FILTER REPLICATE_DO_DB = (d1) FOR CHANNEL channel_1;

-- Wildcard table filters (must be quoted strings)
CHANGE REPLICATION FILTER
    REPLICATE_WILD_DO_TABLE = ('db1.old%');
CHANGE REPLICATION FILTER
    REPLICATE_WILD_IGNORE_TABLE = ('db1.new%', 'db2.new%');

-- Rewrite db1 (source) -> db2 (replica)
CHANGE REPLICATION FILTER REPLICATE_REWRITE_DB = ((db1, db2));

-- Two rewrite rules
CHANGE REPLICATION FILTER
    REPLICATE_REWRITE_DB = ((dbA, dbB), (dbC, dbD));

-- Clear all DO_DB and IGNORE_DB rules
CHANGE REPLICATION FILTER
    REPLICATE_DO_DB = (), REPLICATE_IGNORE_DB = ();
```

---

### CHANGE REPLICATION SOURCE TO

```sql
CHANGE REPLICATION SOURCE TO option [, option] ... [channel_option]

option: {
    SOURCE_BIND = 'interface_name'
  | SOURCE_HOST = 'host_name'
  | SOURCE_USER = 'user_name'
  | SOURCE_PASSWORD = 'password'
  | SOURCE_PORT = port_num
  | PRIVILEGE_CHECKS_USER = {NULL | 'account'}
  | REQUIRE_ROW_FORMAT = {0 | 1}
  | REQUIRE_TABLE_PRIMARY_KEY_CHECK = {STREAM | ON | OFF | GENERATE}
  | ASSIGN_GTIDS_TO_ANONYMOUS_TRANSACTIONS = {OFF | LOCAL | uuid}
  | SOURCE_LOG_FILE = 'source_log_name'
  | SOURCE_LOG_POS = source_log_pos
  | SOURCE_AUTO_POSITION = {0 | 1}
  | RELAY_LOG_FILE = 'relay_log_name'
  | RELAY_LOG_POS = relay_log_pos
  | SOURCE_HEARTBEAT_PERIOD = interval
  | SOURCE_CONNECT_RETRY = interval
  | SOURCE_RETRY_COUNT = count
  | SOURCE_CONNECTION_AUTO_FAILOVER = {0 | 1}
  | SOURCE_DELAY = interval
  | SOURCE_COMPRESSION_ALGORITHMS = 'algorithm[,algorithm]...'
  | SOURCE_ZSTD_COMPRESSION_LEVEL = level
  | SOURCE_SSL = {0 | 1}
  | SOURCE_SSL_CA = 'ca_file_name'
  | SOURCE_SSL_CAPATH = 'ca_directory_name'
  | SOURCE_SSL_CERT = 'cert_file_name'
  | SOURCE_SSL_CRL = 'crl_file_name'
  | SOURCE_SSL_CRLPATH = 'crl_directory_name'
  | SOURCE_SSL_KEY = 'key_file_name'
  | SOURCE_SSL_CIPHER = 'cipher_list'
  | SOURCE_SSL_VERIFY_SERVER_CERT = {0 | 1}
  | SOURCE_TLS_VERSION = 'protocol_list'
  | SOURCE_TLS_CIPHERSUITES = 'ciphersuite_list'
  | SOURCE_PUBLIC_KEY_PATH = 'key_file_name'
  | GET_SOURCE_PUBLIC_KEY = {0 | 1}
  | NETWORK_NAMESPACE = 'namespace'
  | IGNORE_SERVER_IDS = (server_id_list)
  | GTID_ONLY = {0 | 1}
}

channel_option:   FOR CHANNEL channel
server_id_list:   [server_id [, server_id] ... ]
```

**Key options:**
- `SOURCE_HOST`, `SOURCE_PORT`, `SOURCE_USER`, `SOURCE_PASSWORD` — Source connection parameters.
- `SOURCE_LOG_FILE` / `SOURCE_LOG_POS` — Binary log coordinates for position-based replication (replica starts reading from this point).
- `SOURCE_AUTO_POSITION = 1` — Use GTID-based replication: the replica connects with `GTID_CONNECT` and requests all transactions it has not yet executed. Requires `gtid_mode = ON` and `enforce_gtid_consistency = ON` on both source and replica. `=0` (default) uses position-based replication.
- `RELAY_LOG_FILE` / `RELAY_LOG_POS` — Relay log coordinates (replica-side).
- `SOURCE_CONNECT_RETRY` — Seconds between connection retries (default 60). `SOURCE_RETRY_COUNT` — Number of retries (default 86400).
- `SOURCE_DELAY` — Seconds the SQL thread lags behind the source (delayed replication); default 0.
- `GTID_ONLY = 1` — Stop persisting file names/positions in the metadata repositories; track them in memory only. Requires `gtid_mode = ON`.
- `PRIVILEGE_CHECKS_USER` — Account used for privilege checks on the applier thread (`NULL` disables).
- `REQUIRE_ROW_FORMAT = 1` — Only accept row-based events.
- `REQUIRE_TABLE_PRIMARY_KEY_CHECK` — How the replica handles source tables without a primary key: `STREAM` (use source setting), `ON`, `OFF`, `GENERATE`.
- `ASSIGN_GTIDS_TO_ANONYMOUS_TRANSACTIONS` — `OFF`, `LOCAL` (assign the replica's own UUID), or a specific `uuid`.
- `SOURCE_CONNECTION_AUTO_FAILOVER = 1` — Enable asynchronous connection failover.
- `SOURCE_SSL*`, `SOURCE_TLS_*`, `GET_SOURCE_PUBLIC_KEY`, `SOURCE_PUBLIC_KEY_PATH` — TLS/encryption options.
- `IGNORE_SERVER_IDS = (id, ...)` — Skip events originating from the listed server IDs.
- `SOURCE_HEARTBEAT_PERIOD` — Seconds between heartbeat packets.
- `SOURCE_COMPRESSION_ALGORITHMS`, `SOURCE_ZSTD_COMPRESSION_LEVEL` — Connection compression.
- `SOURCE_BIND`, `NETWORK_NAMESPACE` — Network binding controls.

**Constraints:**
- Requires the `REPLICATION_SLAVE_ADMIN` privilege (or the deprecated `SUPER`).
- Options not specified retain their current value (with specific exceptions documented in the manual).
- String values for `SOURCE_HOST` and other options are checked for linefeed (`\n` / `0x0A`) characters; presence causes the statement to fail.
- `FOR CHANNEL channel` applies the change to a specific channel. With no clause and only the default channel, it applies to the default channel (named `""`). With multiple channels configured, every statement must name a channel.
- Some options are allowed while the replica threads are running (depending on thread state); using `STOP REPLICA` first is still supported and is the safest approach.
- The old name `CHANGE MASTER TO` (with `MASTER_*` options) is removed in 8.4.

**Examples:**
```sql
-- Position-based replication
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'source.example.com',
    SOURCE_PORT = 3306,
    SOURCE_USER = 'repl',
    SOURCE_PASSWORD = 'password',
    SOURCE_LOG_FILE = 'source-bin.000001',
    SOURCE_LOG_POS = 4;

-- GTID-based replication
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'source.example.com',
    SOURCE_USER = 'repl',
    SOURCE_PASSWORD = 'password',
    SOURCE_AUTO_POSITION = 1;

-- Add a second channel on a multi-source replica
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = 'host1', SOURCE_PORT = 3002
    FOR CHANNEL 'channel2';
```

---

### RESET REPLICA

```sql
RESET REPLICA [ALL] [channel_option]

channel_option:  FOR CHANNEL channel
```

**Options:**
- `ALL` — Also delete the replication metadata repositories and remove the channel configuration (connection parameters, `IGNORE_SERVER_IDS`, channel-specific filters on deleted channels). After `RESET REPLICA ALL`, a fresh `CHANGE REPLICATION SOURCE TO` is required to reuse the instance as a replica.
- `FOR CHANNEL channel` — Apply to a specific channel. `ALL` + `FOR CHANNEL` deletes that channel.

**Behavior:**
- Makes the replica forget its position in the source's binary log.
- Clears the replication metadata repositories, deletes all relay log files, and starts a new relay log file.
- Resets to 0 the replication delay set via `SOURCE_DELAY`.
- Does *not* change connection parameters (`SOURCE_HOST`, `SOURCE_PORT`, `SOURCE_USER`, `SOURCE_PASSWORD`, `PRIVILEGE_CHECKS_USER`, `REQUIRE_ROW_FORMAT`, `REQUIRE_TABLE_PRIMARY_KEY_CHECK`, `ASSIGN_GTIDS_TO_ANONYMOUS_TRANSACTIONS`) — use `CHANGE REPLICATION SOURCE TO` to change those, or `RESET REPLICA ALL` to clear them.
- Does *not* change replication filter settings. `RESET REPLICA ALL` does remove channel-specific filters on deleted channels.
- With `GTID_ONLY` set on the channel, `RESET REPLICA` synchronizes the metadata repositories (rather than deleting them); `RESET REPLICA ALL` deletes them.
- Connection parameters are preserved across crash/restart between `RESET REPLICA` and `START REPLICA` (stored in `mysql.slave_master_info` / `mysql.slave_relay_log_info`).
- Causes an implicit commit of any ongoing transaction.
- Replicated temporary tables held by the SQL thread when stopped are deleted.

**Constraints:**
- Requires the `RELOAD` privilege.
- The replication SQL thread and I/O (receiver) thread must be stopped first — use `STOP REPLICA` on a running replica before issuing `RESET REPLICA`.
- On a Group Replication member, the member status must be `OFFLINE` (plugin loaded but not in a group); use `STOP GROUP_REPLICATION` to take a member offline first.
- With `gtid_mode = ON`, `RESET REPLICA` has *no effect* on the GTID execution history (`gtid_executed`, `gtid_purged`, `mysql.gtid_executed`). Use `RESET BINARY LOGS AND GTIDS` to reset GTID history.
- On NDB Cluster, clears `mysql.ndb_apply_status`; override with `SET GLOBAL @@ndb_clear_apply_status=OFF` before `RESET REPLICA`.

**Examples:**
```sql
STOP REPLICA;
RESET REPLICA;                 -- forget position, keep connection params
RESET REPLICA ALL;             -- also remove connection params & filters
RESET REPLICA ALL FOR CHANNEL 'channel2';  -- delete just channel2
```

---

### START REPLICA

```sql
START REPLICA [thread_types] [until_option] [connection_options] [channel_option]

thread_types:
    [thread_type [, thread_type] ... ]
thread_type:
    IO_THREAD | SQL_THREAD

until_option:
    UNTIL {
        {SQL_BEFORE_GTIDS | SQL_AFTER_GTIDS} = gtid_set
      | SOURCE_LOG_FILE = 'log_name', SOURCE_LOG_POS = log_pos
      | RELAY_LOG_FILE = 'log_name', RELAY_LOG_POS = log_pos
      | SQL_AFTER_MTS_GAPS
    }

connection_options:
    [USER='user_name'] [PASSWORD='user_pass']
    [DEFAULT_AUTH='plugin_name'] [PLUGIN_DIR='plugin_dir']

channel_option:
    FOR CHANNEL channel
```

**Thread types:**
- No thread type (or both) — start all replication threads.
- `IO_THREAD` — start the receiver thread (reads events from source into relay log).
- `SQL_THREAD` — start the applier thread(s). On a multithreaded replica (`replica_parallel_workers > 0`), starts the coordinator plus all applier workers.

**UNTIL clause (operates on the SQL/applier thread; ignored if only `IO_THREAD` is started):**
- `SOURCE_LOG_FILE = 'file', SOURCE_LOG_POS = pos` — Process transactions up to (and including the nearest transaction boundary at/after) the given source binary log position.
- `RELAY_LOG_FILE = 'file', RELAY_LOG_POS = pos` — Same, but identified by relay log file/position.
- `SQL_BEFORE_GTIDS = gtid_set` — Stop *before* applying any transaction in the given GTID set (the matched transaction is not applied).
- `SQL_AFTER_GTIDS = gtid_set` — Stop after all transactions in the given GTID set have been applied. In 8.4 this no longer forces single-threaded mode.
- `SQL_AFTER_MTS_GAPS` — (Multithreaded replica only) process until no gaps remain in the executed transaction sequence; used before switching to single-threaded mode.

**Connection options (pluggable auth; only valid when starting the receiver thread, not `SQL_THREAD` alone):**
- `USER` — replication account name (required if `PASSWORD` is used; cannot be empty/null).
- `PASSWORD` — account password (sent in plain text to the replica server; masked in logs).
- `DEFAULT_AUTH` — authentication plugin name (default: MySQL native auth).
- `PLUGIN_DIR` — location of the auth plugin.

**Constraints:**
- Requires the `REPLICATION_SLAVE_ADMIN` privilege (or the deprecated `SUPER`).
- Causes an implicit commit of an ongoing transaction.
- `FOR CHANNEL channel` applies to a specific channel. With no channel clause and only the default channel, applies to the default; with multiple channels and no clause, starts the specified threads for all channels.
- The Group Replication channels (`group_replication_applier`, `group_replication_recovery`) are managed automatically: `START REPLICA` cannot be used with `group_replication_recovery` at all, and should only be used with `group_replication_applier` when Group Replication is not running (that channel has only an applier thread, so use `SQL_THREAD` without `IO_THREAD`).
- `START REPLICA` returns after the threads have started, but the receiver may not yet have connected to the source, and an applier may stop immediately on an error. The statement does not monitor threads after start — check `SHOW REPLICA STATUS` and the error log.

**Examples:**
```sql
START REPLICA;                                  -- all threads, default channel
START REPLICA SQL_THREAD;                       -- applier only
START REPLICA IO_THREAD;
START REPLICA FOR CHANNEL 'channel1';

-- Stop after reaching a source binlog position
START REPLICA UNTIL SOURCE_LOG_FILE = 'mysql-bin.000003', SOURCE_LOG_POS = 100;

-- Stop after all GTIDs in a set are applied
START REPLICA UNTIL SQL_AFTER_GTIDS = '3E11FA47-71CA-11E1-9E33-C80AA9429562:11-56';

-- Close MTS gaps before switching to single-threaded
START REPLICA UNTIL SQL_AFTER_MTS_GAPS;
SET @@GLOBAL.replica_parallel_workers = 0;
START REPLICA SQL_THREAD;

-- With inline credentials
START REPLICA USER='repl' PASSWORD='password' DEFAULT_AUTH='caching_sha2_password';
```

---

### STOP REPLICA

```sql
STOP REPLICA [thread_types] [channel_option]

thread_types:
    [thread_type [, thread_type] ... ]
thread_type:
    IO_THREAD | SQL_THREAD

channel_option:
    FOR CHANNEL channel
```

**Thread types:**
- No thread type (or both) — stop all replication threads.
- `IO_THREAD` — stop the receiver thread.
- `SQL_THREAD` — stop the applier thread(s). For the Group Replication applier channel (which has no receiver thread), `SQL_THREAD` stops the channel completely.

**Constraints:**
- Requires the `REPLICATION_SLAVE_ADMIN` privilege (or the deprecated `SUPER`).
- Causes an implicit commit of an ongoing transaction.
- `gtid_next` must be set to `AUTOMATIC` before issuing this statement.
- Recommended best practice: execute `STOP REPLICA` on the replica before shutting down the replica server.
- `FOR CHANNEL channel` applies to a specific channel. With no channel clause and multiple channels, stops the specified threads for all channels.
- Cannot be used with the `group_replication_recovery` channel; should only be used with `group_replication_applier` when Group Replication is not running.
- Timeout: `rpl_stop_replica_timeout` controls how long the statement waits before returning an error. After timeout, the client stops waiting, but the stop instruction remains in effect and is applied once the threads are no longer busy.
- On a multithreaded replica, any gaps in the executed transaction sequence are closed as part of stopping the worker threads. If the replica is stopped unexpectedly mid-`STOP REPLICA`, the executed sequence may become inconsistent.
- With row-based logging on the source and nontransactional tables being replicated, `STOP REPLICA` (or `STOP REPLICA SQL_THREAD`) waits up to 60 seconds for the current event group to complete before shutdown; otherwise an error is logged. Use `KILL QUERY`/`KILL CONNECTION` for the SQL thread to override.
- With statement-based replication, issue `STOP REPLICA` before `CHANGE REPLICATION SOURCE TO` if `Replica_open_temp_tables > 0` to avoid the `ER_WARN_OPEN_TEMP_TABLES_MUST_BE_ZERO` warning.

**Examples:**
```sql
STOP REPLICA;                       -- all threads, default channel
STOP REPLICA SQL_THREAD;
STOP REPLICA IO_THREAD;
STOP REPLICA FOR CHANNEL 'channel1';
```

---

## 15.4.3 SQL Statements for Controlling Group Replication

### START GROUP_REPLICATION

```sql
START GROUP_REPLICATION
    [USER='user_name']
    [, PASSWORD='user_pass']
    [, DEFAULT_AUTH='plugin_name']
```

Starts Group Replication on the local member.

**Options (credentials for the `group_replication_recovery` distributed-recovery channel):**
- `USER` — replication user for distributed recovery. Cannot be empty/null, and cannot be omitted if `PASSWORD` is specified.
- `PASSWORD` — password for the replication user. Cannot be encrypted, but is masked in the query log.
- `DEFAULT_AUTH` — authentication plugin name (default: MySQL native authentication, `mysql_native_password`). The donor may override this hint.

**Constraints:**
- Requires the `GROUP_REPLICATION_ADMIN` privilege (or the deprecated `SUPER`).
- If `super_read_only = ON` is set and the member should join as a primary, `super_read_only` is set to `OFF` once Group Replication successfully starts.
- A server in single-primary mode should use `skip_replica_start = ON`; otherwise it cannot join as a secondary.
- Credentials specified here are saved in memory only — removed by `STOP GROUP_REPLICATION` or server shutdown. Must be supplied again on the next manual start.
- Therefore not compatible with `group_replication_start_on_boot = ON` (auto start). For auto-start, set credentials via `CHANGE REPLICATION SOURCE TO` on the `group_replication_recovery` channel instead.
- Credentials specified on `START GROUP_REPLICATION` take precedence over those set via `CHANGE REPLICATION SOURCE TO` for the recovery channel.
- While rejoining, the member may show `OFFLINE` or `ERROR` before compatibility checks complete; while catching up, it shows `RECOVERING`.

**Bootstrap example (first member):**
```sql
SET GLOBAL group_replication_bootstrap_group = ON;
START GROUP_REPLICATION;
SET GLOBAL group_replication_bootstrap_group = OFF;
```

**Add a member / specify credentials:**
```sql
START GROUP_REPLICATION USER='repl' PASSWORD='password' DEFAULT_AUTH='caching_sha2_password';
```

---

### STOP GROUP_REPLICATION

```sql
STOP GROUP_REPLICATION
```

Stops Group Replication on the local member and removes it from the group.

**Constraints:**
- Requires the `GROUP_REPLICATION_ADMIN` privilege (or the deprecated `SUPER`).
- As soon as issued, the member is set to `super_read_only = ON` so no writes can occur while Group Replication stops.
- Any other asynchronous replication channels running on the member are also stopped.
- User credentials supplied on the prior `START GROUP_REPLICATION` are removed from memory and must be re-supplied on next start.
- Unlike `STOP REPLICA`, this statement does *not* implicitly commit in-progress transactions (an extra commit would leave the member inconsistent with the group and break rejoin). It cannot be issued while a GTID is assigned as the value of `gtid_next`.
- Use with extreme caution: the instance leaves the group and is no longer protected by Group Replication's consistency guarantees. Ensure applications can no longer connect before issuing it, to avoid stale reads.
- `group_replication_components_stop_timeout` (default 300s) controls how long Group Replication waits for each module to finish ongoing work before forcing shutdown.

**Example:**
```sql
STOP GROUP_REPLICATION;
```
