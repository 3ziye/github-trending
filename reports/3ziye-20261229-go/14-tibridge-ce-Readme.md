# TiBridge CE

[简体中文](README.zh.md) · English

TiBridge CE is the open-source edition of TiBridge DTS. Use the web console to copy database tables once or keep them in sync with log-based change data capture (CDC). Compare source and target rows before cutover.

[Docker Compose](#docker-compose) · [Linux installer](#linux-installer) · [Releases](https://github.com/motease/tibridge-ce/releases) · [Tested database pairs (Chinese)](engine/COMPATIBILITY.md)

## Try a migration to TiDB

**[MySQL → TiDB: replicate two orders](#replicate-orders-from-mysql-to-tidb).** Copy the first order, insert a second one on MySQL, then query TiDB to verify that CDC picked it up.

For other sources, follow the step-by-step guides in Chinese: [PostgreSQL → TiDB](docs/migrate-postgresql-to-tidb.zh.md) · [SQL Server → TiDB](docs/migrate-sqlserver-to-tidb.zh.md) · [Oracle → TiDB](docs/migrate-oracle-to-tidb.zh.md).

Migrating **from** TiDB? See the [TiDB source examples](engine/tests/ce/tidb-source/README.md). Supported types and setup requirements vary by database pair.

## Features

- **Schema migration and mapping.** Use existing target tables or have TiBridge create them from the mapping. You can rename tables and columns. Support for column types, primary keys, indexes, and defaults depends on the database pair.
- **Full copy and ongoing replication.** Run a one-time copy or choose log-based CDC to replicate inserts, updates, and deletes after the initial copy. Full-copy speed and reader concurrency are configurable.
- **Monitoring and recovery.** View schema preparation, full copy, and ongoing replication by table. Resume an interrupted task when its checkpoint and the corresponding source logs are available.
- **Data comparison and repair.** Compare selected tables or rows using filters. Once you confirm the source is authoritative, repair target differences within the same scope.

## Add a table to a running task

In a running log-based CDC task, open **Task configuration**, click **Add table**, select one source table and verify the mapping. Click **Add and start sync**. Repeat for each additional table. Existing tables continue streaming while the new table takes its own snapshot and streams changes from that position.

- Use a dedicated, empty target. Automatic creation can create missing tables. For existing-table or custom DDL tasks, prepare the new target first. Custom DDL applies to the original tables. Full resync clears the added tables while preserving their pre-existing definitions.
- Each addition starts with its own process and checkpoint. Budget for connections and log retention. PostgreSQL needs an extra replication slot and WAL sender per added table. Changes across processes may become visible at different times.
- Once the new table’s snapshot and changes through the handoff point are durable, the original process takes over without stopping existing tables. The handoff depends on the source. The configured destination and column mappings stay in effect. Restart pre-upgrade processes once to load this feature.
  - **MySQL** uses the server identity and binlog file and offset. **PostgreSQL 11+** checks the WAL position and publication membership. Under sustained writes, the temporary reader selects a commit and waits for a durable target checkpoint before handoff. The temporary slot and publication are then released.
  - **SQL Server** verifies the CDC capture instance and database identity and merges reads at a complete LSN window. **Oracle** checks both the committed SCN and the redo still needed by open transactions before expanding the LogMiner query. Fixed-SCN snapshots use the durable target window for handoff and retain the original mining buffer across restarts.
  - **TiDB** transfers local supervision to the original process when the new changefeed has caught up to the recorded TSO. Remote changefeeds and their checkpoints remain separate. Adding a table does not pause or rewrite the original feed.
- Use ordinary tables with stable schemas. A table keeps its own reader until the engine proves a safe boundary. Special modes such as MySQL GTID failover, PostgreSQL ordered commit and incompatible creation policies keep separate readers. Oracle object isolation hands additions to the primary capture only. Single-table retries remain independent. Fixed-SCN fusion can also take over LOB tables with a validated commit-time read key. Changes spanning separate streams may reach the target at different times.
- All tables appear together under **Sync progress** and **Task configuration**. Progress and write counts cover the whole task. Checkpoints appear per worker. Retry a failed table from its row. You can cancel an addition that failed preflight before its first launch. Pausing, resuming, stopping or deleting the task also controls its added tables.
- Manual comparison selects all tables by default and lets you choose a subset. Scheduled comparisons include added tables. Repairs and rechecks use the previ