# System Administration

## Monitoring

Use `docker stats` to show CPU, memory, network read/writes, and total disk read/writes for running containers.
Also use prometheus metrics to monitor individual container health (see: [Metrics](../user-guide/120-observability/20-metrics.md)).

## JVM

### Diagnosing JVM memory problems

If the JVM was started with `-XX:NativeMemoryTracking=summary`, use this to get an overview (see [here](https://trustmeiamadeveloper.com/2016/03/18/where-is-my-memory-java/) for more details):

```shell
docker exec -it or-manager-1 /usr/bin/jcmd 1 VM.native_memory summary
```

Otherwise, use [`jstat`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jstat.html) to monitor a running system/JVM. 

Get current memory configuration:

```shell
docker exec -it or-manager-1 /usr/bin/jstat -gccapacity 1
```

Output contains:

```
NGCMN: Minimum new generation capacity (kB).
NGCMX: Maximum new generation capacity (kB).
NGC: Current new generation capacity (kB).
S0C: Current survivor space 0 capacity (kB).
S1C: Current survivor space 1 capacity (kB).
EC: Current eden space capacity (kB).
OGCMN: Minimum old generation capacity (kB).
OGCMX: Maximum old generation capacity (kB).
OGC: Current old generation capacity (kB).
OC: Current old space capacity (kB).
MCMN: Minimum metaspace capacity (kB).
MCMX: Maximum metaspace capacity (kB).
MC: Metaspace capacity (kB).
CCSMN: Compressed class space minimum capacity (kB).
CCSMX: Compressed class space maximum capacity (kB).
CCSC: Compressed class space capacity (kB).
YGC: Number of young generation GC events.
FGC: Number of full GC events.
```

The following command will connect to a Manager and print garbage collection statistics (polling 1000 times, waiting for 2.5 seconds):

```shell
docker exec -it or-manager-1 /usr/bin/jstat -gcutil 1 2500 1000
```

The output contains:

```
S0: Survivor space 0 utilization as a percentage of the space's current capacity.
S1: Survivor space 1 utilization as a percentage of the space's current capacity.
E: Eden space utilization as a percentage of the space's current capacity.
O: Old space utilization as a percentage of the space's current capacity.
M: Metaspace utilization as a percentage of the space's current capacity.
CCS: Compressed class space utilization as a percentage.
YGC: Number of young generation GC events.
YGCT: Young generation garbage collection time.
FGC: Number of full GC events.
FGCT: Full garbage collection time.
GCT: Total garbage collection time.
```

Force garbage collection with: 

```shell
docker exec -it or-manager-1 /usr/bin/jcmd 1 GC.run
```

### Install the JDK
By default the manager Docker image only contains a JRE; many java profiling tools are available in the JDK so to install within a running manager container:
```shell
docker exec or-manager-1 /bin/bash -c 'microdnf --setopt=install_weak_deps=0 --setopt=tsflags=nodocs install -y java-21-openjdk-devel && microdnf clean all && rpm -q java-21-openjdk-devel'
```

### Performing a heap dump (`jmap`)

The [`jmap`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jmap.html) tool within the JDK can be used to create a heap dump of a running JVM.

#### Create heap dump
```shell
docker exec or-manager-1 /bin/bash -c 'jmap -dump:live,format=b,file=/dump.hprof 1'
```

#### Copy to Docker host
```shell
docker cp or-manager-1:/dump.hprof ~
```

#### Use scp to copy from Docker host to local machine
```shell
scp {HOST}:~/dump.hprof ~
```

You can then explore the heap dump with an IDE or other tool.

### Performing a thread dump (`jstack`)
The [`jstack`](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jstack.html) tool within the JDK can be used to create a thread dump of a running JVM.

#### Create thread dump
```shell
docker exec or-manager-1 /bin/bash -c 'jstack -l 1 > /threads.txt'
```

#### Copy to Docker host
```shell
docker cp or-manager-1:/threads.txt ~
```

#### Use scp to copy from Docker host to local machine
```shell
scp {HOST}:~/threads.txt ~
```

You can then explore the thread dump with an IDE or other tool.

---


## Database
This document summarizes the database performance, storage footprint, and system efficiency of the OpenRemote instance before and after enabling TimescaleDB Hypercore compression features. It serves as a reference for System Administrators to understand the expected baselines, trade-offs, and critical maintenance thresholds.

---

Use the following docker command to access the database on the docker host:
```shell
docker exec -it or-postgresql-1 psql -U postgres -d openremote
```

### Datapoint retention
Asset datapoints are kept indefinitely by default. To purge older datapoints, set the `OR_DATA_POINTS_MAX_AGE_WEEKS` environment variable on the manager to the number of weeks to keep; a value of `0` or less disables purging.

The purge runs daily (first at around 03:00 after startup) and uses TimescaleDB's `drop_chunks()` to remove whole chunks of the `asset_datapoint` table. Chunks cover 7 days by default (see [Chunk interval](#chunk-interval)), so a chunk is only removed once all of its data is older than the retention period; datapoints can therefore be kept up to one chunk interval longer than configured.

Deprecated settings:
* `OR_DATA_POINTS_MAX_AGE_DAYS` is still used when `OR_DATA_POINTS_MAX_AGE_WEEKS` is not set; the value is rounded up to whole weeks and a warning is logged.
* The `dataPointsMaxAgeDays` attribute meta item no longer sets retention for individual attributes. If it is present on any attribute, its largest value (rounded up to whole weeks) is used as the minimum retention period for all datapoints. It can therefore only increase retention, and has no effect when purging is disabled. Remove it from attributes if you do not want it to extend retention.

### Chunk interval
The `asset_datapoint` table is a TimescaleDB hypertable split into chunks by time. The chunk currently being written is kept uncompressed (in the rowstore), where the rows of every attribute are interleaved in the order they arrive. A columnstore policy compresses each chunk 1 day after it ends; compressed rows are grouped by asset and attribute, so a query for one attribute only reads that attribute's data. Reading one attribute from an uncompressed chunk that is not cached in memory reads most of the chunk from disk, which can make a chart query over recent data take tens of seconds.

Chunks cover 7 days by default. Set the `OR_DATA_POINTS_CHUNK_INTERVAL_DAYS` environment variable on the manager to change this; it is applied on startup to chunks created from then on, and existing chunks keep their range. When it is not set, the interval in the database is left as it is. Guidelines:
* The chunk being written, including its indexes, should fit in `shared_buffers` (about 25% of the database RAM, see the 25% rule below). For example, a system writing 1.7GB of datapoints a day should use 1 day chunks unless `shared_buffers` is well over 12GB.
* Every query that filters relative to the current time (as chart and export queries do) pays a planning cost for every chunk in the table, and a query over a long time range takes a lock for every chunk it reads (see `max_locks_per_transaction`). Only reduce the interval when the size guideline requires it, and combine small chunks with a retention period (`OR_DATA_POINTS_MAX_AGE_WEEKS`).
* Small chunks on a low volume system compress less well, as each attribute only has a few rows per chunk.

The `pg_datapoint_chunk_memory_ratio` metric (the projected size of the chunk being written divided by `shared_buffers`) shows when the interval should be reduced; it should stay below `1`.

On systems upgraded from a version that compressed chunks 7 days after they ended, the first run of the columnstore policy after the upgrade compresses the previous chunk, which can take a while and use a lot of memory on a busy system.

### Storage & compression
Enabling Hypercore compression drastically reduced the database storage footprint by converting uncompressed historical row-data into highly compressed columnar structures.

| Metric               | Before Hypercore | After Hypercore | Improvement    |
|:---------------------| :--- | :--- |:---------------|
| Total DB Disk Size   | 225.5 GB | 16.1 GB | ~93% Reduction |
| Datapoint Table Size | 219.6 GB | 10.0 GB | ~95% Reduction |
| Index Size           | 130.8 GB | 3.4 GB | ~97% Reduction |
| Compression Ratio    | N/A | ~61.8x | -              |

The massive reduction in index size occurs because TimescaleDB discards traditional B-Tree indexes on compressed chunks, relying instead on lightweight columnar metadata.

---

### Memory & cache efficiency
Prior to compression, the database footprint vastly exceeded the allocated Docker memory, resulting in severe disk thrashing and Out-Of-Memory (OOM) risks. Post-compression, the active data easily fits within PostgreSQL's `shared_buffers`.

| Metric                       | Before Hypercore | After Hypercore |
|:-----------------------------| :--- |:----------------|
| Overall Cache Hit Ratio      | 5.6% | 95.3%           |
| Uncompressed Cache Hit Ratio | 0.5% | 91.9%           |

A >95% cache hit ratio means PostgreSQL is serving almost all queries instantly from RAM. To maintain this efficiency, ensure that the Docker `shm_size` (Shared Memory) is appropriately configured to be slightly larger (e.g., +10-20%) than the PostgreSQL `shared_buffers` setting to prevent startup crashes.

---

### Query performance benchmarks
Query execution times were fundamentally transformed. Heavy historical aggregations that previously choked the database are now highly optimized, with a minor architectural trade-off for ultra-fast, single-point queries.

| Query Type        | Example | Before (ms) | After (ms) | Change               |
|:------------------| :--- | :--- | :--- |:---------------------|
| Overall Average   | All Queries | ~4,359 ms | ~436 ms | ~90% Faster          |
| Heavy Aggregation | `4hOF-kwMax_Daily_MinMaxAvg_30d` | 44,442.0 ms | 583.9 ms | 98.6% Faster         |
| Heavy Aggregation | `2pPI-power_Daily_MinMaxAvg_30d` | 9,951.1 ms | 284.2 ms | 97.1% Faster         |
| Heavy Aggregation | `4jp8-power_Daily_MinMaxAvg_30d` | 7,815.3 ms | 158.4 ms | 97.9% Faster         |
| Light Micro-Query | `4hOF-kwMin_Hourly_Avg_7d` | 4.4 ms | 157.1 ms | (Expected Trade-off) |

* The Win: Complex, multi-day historical aggregations improved by 97-98%, eliminating 40+ second query timeouts.
* The Trade-off: Micro-queries taking \<10ms previously will now take ~50-150ms. This is expected behavior; querying compressed chunks requires on-the-fly decompression CPU overhead to unpack the columnar data back into rows.

---

### Critical maintenance guidelines

Here's a summary of critical PostgreSQL memory settings:

### PostgreSQL & Docker Memory Summary

| Setting / Limit        | Scope | Primary Purpose | How it relates to Hypercore & Docker                                                                                                 |
|:-----------------------| :--- | :--- |:-------------------------------------------------------------------------------------------------------------------------------------|
| Total Container RAM    | Docker Limit | The absolute physical ceiling. | If the combined database footprint exceeds this, the Linux OOM killer crashes the container.                                         |
| `shm_size`             | Docker Limit | Sets the maximum allowed size for the shared memory file system (`/dev/shm`). | Must be set ~10-20% higher than `shared_buffers` so the database has permission to allocate its global cache.                        |
| `shared_buffers`       | Global Postgres Cache | The main memory pool where PostgreSQL caches active data. | Holds the highly compressed Hypercore columnar blocks. Needs to fit entirely inside Docker's `shm_size`.                             |
| `maintenance_work_mem` | Local Postgres Memory | A dedicated workspace for heavy background maintenance tasks. | Critical for compression. Used to sort raw data before compressing it into chunks. If set too high, it causes an OOM crash.          |
| `work_mem`             | Local Postgres Memory | Workspace for everyday query operations (sorting, joining, grouping). | Multiplies rapidly. It is allocated *per operation*. Used to temporarily decompress columnar chunks back into rows for user queries. |
| `effective_cache_size` | Query Planner Hint | Estimates how much RAM the Linux OS has left over for caching files. | Does not allocate RAM. Helps the query planner decide the fastest way to scan compressed Hypercore blocks.                           |

The Golden Rule: `shared_buffers` (Fixed) + `maintenance_work_mem` (Spiky) + `work_mem` (Highly Spiky) must never exceed the Total Container RAM.
Note that `maintenance_work_mem` can be allocated by each autovacuum worker (see `autovacuum_max_workers`, default `3`) and `work_mem` by each sort or hash operation of each active query, so a single query can use several multiples of `work_mem`.
A more realistic worst case is therefore `shared_buffers` + (`autovacuum_max_workers` x `maintenance_work_mem`) + (active connections x `work_mem` x a few operations per query).
The manager and Keycloak connection pools can hold dozens of connections, so keep `work_mem` modest.

To keep the instance healthy and prevent Docker crashes, you can follow these guidelines:

1. Calculate the size N of the chunk being written once it is full (see the `pg_datapoint_projected_chunk_size` metric, or multiply `pg_datapoint_write_rate_per_day` by the chunk interval in days, or use the approximate calculation ~1 million datapoints = 300MB); if this needs more RAM than is available, reduce the chunk interval (see [Chunk interval](#chunk-interval))
2. Calculate minimum RAM size P = (4 x N) = 1.2GB (Round up to 2GB here)
3. Set `shared_buffers` at 25% RAM (0.25 x P) = 512MB
4. Set `shm_size` (`shared_buffers` + ~20%) = ~614MB (Round up to a clean number 1GB)
5. Set `maintenance_work_mem` (0.125 x P) = 250MB (Round up to a clean number 256MB)
6. Set `work_mem` (1% x P) = 16MB (or larger if there are few concurrent connections)
7. Set `effective_cache_size` (P - `shared_buffers`) = 1.5GB
8. Actively monitor `pg_hot_update_percent` metric to attain a >90% HOT update percentage; tweak the asset table `fillfactor` to achieve this (OpenRemote sets the asset table `fillfactor` to 90% in a DB migration; the PostgreSQL default is 100%). If the HOT update percentage is already above 90%, `fillfactor` does not need further tuning.

Apply this config in Docker Compose yaml as follows (use environment variables for convenience).
The default values shown are the minimal values used in `profile/deploy.yml` and are only suitable for small instances; override them with the environment variables for larger instances, e.g. for the 2GB example above set `OR_DB_RAM=2G`, `OR_DB_SHM=1gb`, `OR_DB_SHARED_BUFFERS=512MB`, `OR_DB_CACHE_SIZE=1536MB`, `OR_DB_MAINTENANCE_WORK_MEM=256MB` and `OR_DB_WORK_MEM=16MB`:
```yaml
services:
  postgresql:
    image: openremote/postgresql:${POSTGRESQL_VERSION:-latest-slim}
    restart: always
    # RAM limits and PostgreSQL memory settings should be set appropriately for the expected load (see documentation)
    shm_size: ${OR_DB_SHM:-156mb}
    deploy:
      resources:
        limits:
          memory: ${OR_DB_RAM:-512M}
    command:
      - postgres
      - -c
      - shared_buffers=${OR_DB_SHARED_BUFFERS:-128MB}
      - -c
      - effective_cache_size=${OR_DB_CACHE_SIZE:-384MB}
      - -c
      - maintenance_work_mem=${OR_DB_MAINTENANCE_WORK_MEM:-56MB}
      - -c
      - work_mem=${OR_DB_WORK_MEM:-4MB}
```

#### Some simple guidelines
* Docker's `shm_size` must be sized appropriately. A simple rule of thumb is to take PostgreSQL `shared_buffers` and add a margin of 10-20%; the `shared_buffers` must fit inside this size (**NOTE: Docker sets this very low by default and this will cause problems for any reasonable size DB)
* Do not run `timescaledb-tune` automatically on container startup. It may miscalculate limits if Docker's cgroup namespaces are restricted.
* Best Practice: Run `timescaledb-tune` with explicit CPU and memory values to avoid known issues with the script not being able to figure out docker aware values itself `timescaledb-tune --memory="2GB" --cpus="2" --dry-run`, the `dry-run` setting ensures no changes are made to the configuration file and instead hardcode the tuned `shared_buffers`, `effective_cache_size`, `maintenance_work_mem` and `work_mem` directly into the `docker-compose.yml` command args.
* The 25% Rule: The chunk being written should never exceed 25% of the total Docker container RAM limit.
* For a 2GB container limit, the `pg_datapoint_projected_chunk_size` metric must stay below 512 MB (`pg_datapoint_chunk_memory_ratio` below `1`).
* If chunks grow too large, queries for recent data are read from disk, and the background compression worker can exhaust RAM during the sorting phase and trigger the Linux OOM killer. Reduce the chunk interval with `OR_DATA_POINTS_CHUNK_INTERVAL_DAYS` (see [Chunk interval](#chunk-interval)); an interval set directly with `set_chunk_time_interval()` is replaced on the next startup when that variable is set.
* The asset table is constantly being updated (whenever an attribute event is written to the attributes JSONB column) this can cause excessive autovacuum executions and can be a significant bottleneck for large asset tables due to the way row updates are handled by PostgreSQL; HOT updates is an optimization PostgreSQL uses to minimize this overhead and the asset table `fillfactor` can be tweaked to optimize this (default: 90%)

#### Monitoring metrics
The [Query Exporter configuration file](https://github.com/openremote/core/blob/main/deployment/query-exporter/config.yaml) exports PostgreSQL metrics for Prometheus.
Most values are point-in-time samples, so some fluctuate with normal database activity:

| Metric                                                   | Healthy value                              | Notes                                                                                                                                                                                               |
| :------------------------------------------------------- | :----------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pg_cache_hit_percentage`                                | >95%                                       | Lower values mean data is regularly read from disk instead of RAM.                                                                                                                                  |
| `pg_connections_stuck`                                   | `0`                                        | Connections idle in a transaction for more than 1 minute. These prevent autovacuum from removing dead rows and cause table bloat.                                                                   |
| `pg_hot_update_percent`                                  | >90% for the `asset` table                 | See step 8 above.                                                                                                                                                                                   |
| `pg_dead_tuple_percent`                                  | Below the autovacuum trigger (about 20%)   | Rises and falls with each autovacuum run on frequently updated tables such as `asset`.                                                                                                              |
| `pg_table_bloat_count`                                   | `0` sustained                              | Tables over 5MB with dead rows above 30% of live rows. Busy tables can briefly cross this threshold between autovacuum runs, so occasional `1` values are expected.                                 |
| `pg_asset_raw_data_size`                                 | A few MB per few thousand assets           | Asset table heap size. Growth without a matching increase in the number of assets indicates bloat, see [Asset table bloat](#asset-table-bloat).                                                     |
| `pg_datapoint_chunk_memory_ratio`                        | Below `1`                                  | Projected size of the chunk being written divided by `shared_buffers`, computed every 12 hours once the chunk is 6 hours old. Above `1`, reduce the chunk interval, see [Chunk interval](#chunk-interval). |
| `pg_datapoint_chunks_needing_compression`                | `0`                                        | Uncompressed chunks that ended longer ago than the columnstore policy `compress_after` plus its schedule interval. Above `0` means the policy is failing or behind; check `pg_background_errors` and `timescaledb_information.job_stats`. |
| `pg_datapoint_uncompressed_chunk_count`                  | `1` or `2`                                 | The chunk being written, plus the previous chunk until the policy compresses it (up to about 1.5 days after each chunk boundary), so with 1 day chunks it is usually `2`. |
| `pg_datapoint_chunk_count`                               | Below about 1,000                          | Every chunk adds query planning time; use a retention period or, if the chunk size allows it, a larger chunk interval. |
| `pg_datapoint_largest_uncompressed_chunk`                | Below 25% of the container RAM limit       | See the 25% rule above. Includes the previous chunk until it is compressed, so `pg_datapoint_projected_chunk_size` is a better guide. |
| `pg_datapoint_uncompressed_blks_hit_total` / `pg_datapoint_uncompressed_blks_read_total` | Hit ratio above 99% | Counters of blocks of uncompressed (rowstore) chunk data served from `shared_buffers` and read from outside it. Compute the hit ratio over a time window, e.g. `rate(hit) / (rate(hit) + rate(read))`; a falling ratio means the chunk being written no longer fits in memory, see [Chunk interval](#chunk-interval). |
| `pg_datapoint_compressed_rowstore_size`                  | About `0` (a few kB per chunk)             | Space still held in the rowstore of compressed chunks, computed daily. Growth means late data not yet moved into the columnstore by the next policy run, or rows removed by `DELETE` leaving full size index files behind; run `REINDEX TABLE` on the affected chunks. |
| `pg_wal_fpi_total` / `pg_wal_records_total`              | A low share of full page images            | Counters of WAL full page images and WAL records. A high share of full page images means checkpoints are too frequent or `wal_compression` is off. |

Alert on sustained values rather than single samples, e.g. `min_over_time(pg_table_bloat_count[30m]) > 0` or an alert rule with `for: 30m`.

#### Asset table bloat
The asset table is updated on every attribute event, so autovacuum runs on it frequently.
If autovacuum cannot remove dead rows for a period of time, e.g. because a connection was left idle in a transaction, the table grows and PostgreSQL does not return the space to the operating system after it has been cleaned up.
Every subsequent autovacuum then has to scan the larger table, which makes each run slower.
A high HOT update percentage does not prevent this.

Compare the size of the asset table heap with its number of rows:
```sql
SELECT count(*) AS assets,
       pg_size_pretty(pg_relation_size('openremote.asset')) AS heap,
       pg_size_pretty(pg_total_relation_size('openremote.asset')) AS total
FROM openremote.asset;
```

PostgreSQL compresses or moves large rows (over about 2kB) to the TOAST table, so the heap should hold at most a few kB per asset.
A heap that is many times larger than that is bloated.

Before compacting the table, check that nothing is holding back cleanup:
```sql
SELECT pid, application_name, client_addr, now() - xact_start AS xact_age, now() - state_change AS idle_for, backend_xmin, left(query, 200) AS last_query
FROM pg_stat_activity
WHERE state = 'idle in transaction';
```

Terminate any long-lived idle transactions with `SELECT pg_terminate_backend(<PID>);`.
To prevent them, PostgreSQL can end sessions that stay idle in a transaction for longer than a timeout.
The `openremote/postgresql` image sets this timeout using the `POSTGRES_IDLE_IN_TRANSACTION_SESSION_TIMEOUT` environment variable on the `postgresql` service (default `10min`, set to `0` to disable), which `profile/deploy.yml` passes through:
```yaml
services:
  postgresql:
    environment:
      POSTGRES_IDLE_IN_TRANSACTION_SESSION_TIMEOUT: ${POSTGRES_IDLE_IN_TRANSACTION_SESSION_TIMEOUT:-10min}
```

Older images ignore this environment variable; for those, set the timeout on the database instead:
```sql
ALTER DATABASE openremote SET idle_in_transaction_session_timeout = '10min';
```
This only applies to new connections, so restart the manager and Keycloak containers to apply it to their connection pools.
The setting is not included in a `pg_dump` of the `openremote` database, so it must be set again after a restore.

Compact the table with `VACUUM FULL`:
```shell
docker exec or-postgresql-1 psql -U postgres -d openremote -c "VACUUM (FULL, VERBOSE, ANALYZE) openremote.asset;"
```

:::warning

`VACUUM FULL` rewrites the table and holds an exclusive lock on it until it completes, which blocks all asset reads and writes. For an asset table of a few thousand rows this takes well under a second, but run it during a quiet period.

:::

The `VERBOSE` output reports how many pages the table occupied before compaction and how many dead row versions could not be removed; if dead row versions cannot be removed, a transaction is still holding back cleanup.

### Backup/Restore
* Create backup: `docker exec or-postgresql-1 pg_dump -Fc openremote -f /tmp/db.bak`
* Optional: Exclude datapoint records from the backup using the following command: `docker exec or-postgresql-1 pg_dump -Fc openremote -f /tmp/db.bak --exclude-table-data='_timescaledb_internal._hyper_*'`
* Copy to the Docker host: `docker cp or-postgresql-1:/tmp/db.bak ~/`
* Remove the backup from within the container: `docker exec or-postgresql-1 rm /tmp/db.bak`
* SCP the backup off the source server onto the destination server: e.g. `scp <HOST>:~/db.bak .`
* On the destination server stop the manager and Keycloak containers and any project specific containers that are using the DB: `docker stop or-manager-1 or-keycloak-1`
* Copy backup into the postgresql container: `docker cp db.bak or-postgresql-1:/tmp/`
* Drop existing DB: `docker exec or-postgresql-1 dropdb openremote`
* Create new DB: `docker exec or-postgresql-1 createdb openremote`
* Add POSTGIS extension: `docker exec or-postgresql-1 psql -U postgres -d openremote -c "CREATE EXTENSION IF NOT EXISTS postgis;"`
* Add Timescale DB extension: `docker exec or-postgresql-1 psql -U postgres -d openremote -c "CREATE EXTENSION IF NOT EXISTS timescaledb;"`
* Run timescale DB pre restore command: `docker exec or-postgresql-1 psql -U postgres -d openremote -c "SELECT timescaledb_pre_restore();"`
* Restore the backup: `docker exec or-postgresql-1 pg_restore -Fc --verbose -U postgres -d openremote /tmp/db.bak`
* Run timescale DB restore command: `docker exec or-postgresql-1 psql -U postgres -d openremote -c "SELECT timescaledb_post_restore();"`
* Start the stopped containers: `docker start or-keycloak-1 or-manager-1`

For more details related to TimescaleDB backup/restore see [here](https://docs.timescale.com/self-hosted/latest/backup-and-restore/pg-dump-and-restore/).

### Recover failed update
The `openremote/postgresql` container should handle automatic updates to the latest TimescaleDB version in the image and also auto migration
to the major version of PostgreSQL in the image (note: you must incrementally go through each major version of the `openremote/postgresql` images i.e. you cannot go from 14.x to 17.x but must go `14.x` -> `15.x` -> `17.x` \[there is no `16.x` image so this can be skipped\]).

The PostgreSQL auto migration process will move `PGDATA` to a sub directory called `old` and create a `new` directory for the initialization of the new major version DB, if the upgrade fails then you will need to manually handle the issue and move files back to the `PGDATA` folder like so:
```bash
docker exec --rm -it -v or_postgresql-data:/var/lib/postgresql/data --entrypoint=bash openremote/postgresql:latest-slim
mv -v data/old/* $PGDATA
rm -r data/new data/old
```

### Attaching DB snapshot to an EC2 instance
For data recovery or testing purposes, it may be desirable to attach a DB snapshot to an existing instance. The following steps explain how to do this using an AWS EC2 EBS snapshot of the Docker volumes.

#### New instance
A volume based on a snapshot can be easily created and attached to a new EC2 instance using the `Provision Host` GitHub action or the `provision_host.sh` bash script directly.

#### Rollback an existing instance using AWS SSM
When using the SSM documents provided in `cloudformation-create-ssm-documents.yml` the rollback process can be completed automatically in just a few minutes. This reduces the number of manual steps required and is therefore less error-prone.
To start the rollback process, select the `replace_volume` SSM document from the AWS SSM console. The document requires only a few parameters to be filled in:

- `SnapshotId` (The ID of the snapshot to restore from)
- `VolumeId` (The ID of the EBS volume to replace with the snapshot)
- `DeleteVolume` (Specifies whether the existing EBS volume should be deleted after replacement. Set to `true` to delete the volume or `false` to keep it.)

When executing the automation, AWS will perform several actions under the hood.

1. Retrieve the instance details for the specified `VolumeId`
2. Create a new EBS volume from the snapshot specified in `SnapshotId`
3. Detach the current EBS volume and attach the newly created volume.
4. Execute the `attach_volume` SSM automation. This automation runs several commands directly on the EC2 instance to mount the volume and update the `fstab` file. The `tag` attached to the EBS volume is also updated to ensure that AWS Data Lifecycle Manager (DLM) targets the volume when creating daily and weekly backups.
5. Based on the `DeleteVolume` parameter, the original EBS volume is either deleted or retained as backup.

#### Manually rollback an existing instance
1. Create a new EBS volume from the EBS snapshot
2. Attach the new EBS volume to the existing EC2 instance using the AWS console or the `aws ec2 attach-volume` command
3. Check the EBS volume is attached as a disk using `lsblk` (assuming it is attached as `/dev/nvme2n1` for remaining steps)
4. Mount the EBS volume `sudo mount -t xfs -o nouuid /dev/nvme2n1 /mnt/snapshot`
5. Change PostgreSQL data volume permissions `sudo chown -R 70:70 /mnt/snapshot/or_postgresql-data/_data`
6. Start a temporary PostgreSQL instance to connect to the snapshot DB. Locate the PostgreSQL data volume shown by `ls /mnt/snapshot` (generally called `or_postgresql-data`) and use that name in the `-v /mnt/snapshot/<YOUR_POSTGRES_VOLUME_NAME>/_data:/var/lib/postgresql/data` mount below.
    ```shell
    sudo docker run -d \
      --rm \
      --name temp_recovery_db \
      -p 5433:5432 \
      -e POSTGRES_PASSWORD=postgres \
      -v /mnt/snapshot/<YOUR_POSTGRES_VOLUME_NAME>/_data:/var/lib/postgresql/data \
      -v /tmp:/export \
      openremote/postgresql:latest
    ```
7. Wait for the DB to be ready. When starting from a large snapshot, this can take a while; check the Docker container logs for the DB-ready message.
8. Extract/Analyze the data as required either by:
   * Exec'ing into the container `docker exec -it temp_recovery_db psql -U postgres -d openremote`
   * Modifying the Manager and Keycloak DB settings to connect to the temporary DB on port 5433.

### Useful resources
- [Shared memory](https://www.instaclustr.com/blog/postgresql-docker-and-shared-memory/#:~:text=Docker%20and%20SHM%2DSize&text=This%20means%20that%20instead%20of,default%2C%20this%20limit%20is%2064MB)
- [Index maintenance](https://wiki.postgresql.org/wiki/Index_Maintenance)
- [Bloat estimation](https://github.com/ioguix/pgsql-bloat-estimation)
- [Query Exporter Documentation](https://github.com/albertodonato/query-exporter)
- [Configuration Format](https://github.com/albertodonato/query-exporter/blob/main/docs/configuration.rst)
- [PostgreSQL Statistics Views](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL Bloat Detection](https://wiki.postgresql.org/wiki/Show_database_bloat)

### Useful queries
Refer to the [Query Exporter configuration file](https://github.com/openremote/core/blob/main/deployment/query-exporter/config.yaml) for useful DB monitoring queries.

#### Adjust asset table fillfactor
```sql
ALTER TABLE asset SET (fillfactor = 80);
```

#### Clear syslogs older than 1 day
`docker exec or-postgresql-1 psql -U postgres -d openremote -c "delete from syslog_event where timestamp < now() - INTERVAL '1day';"`

#### Export all asset data points
```sql
copy asset_datapoint to '/var/lib/postgresql/datapoints.csv' delimiter ',' CSV;
```

or with asset names instead of IDs and a header row in the export:
```sql
copy (select ad.timestamp, a.name, ad.attribute_name, ad.value from asset_datapoint ad, asset a where ad.entity_id = a.id) to '/var/lib/postgresql/datapoints.csv' delimiter ',' CSV HEADER;
```

#### Export a subset of asset data points (asset and direct child assets)
```sql
copy (select ad.timestamp, a.name, ad.attribute_name, value from asset_datapoint ad, asset a where ad.entity_id = a.id and (ad.entity_id = 'ID1' or a.parent_id = 'ID1')) to '/var/lib/postgresql/datapoints.csv' delimiter ',' CSV HEADER;
```

#### Delete all asset datapoints older than N days
```sql
delete from asset_datapoint where timestamp < now() - INTERVAL '7 days';
```
On compressed chunks a `delete` is slow because the affected chunks must be decompressed. Dropping whole chunks is much faster, but only removes chunks whose data is entirely older than the given interval:
```sql
select drop_chunks('asset_datapoint', older_than => INTERVAL '4 weeks');
```

#### Accessing the exported CSV file
```shell
docker cp <PROJECT_NAME>-postgresql-1:/deployment/datapoints.csv ./
```

#### Importing asset data points
To import data points stored in multiple exports (with potential duplicates) then first create a temp table:
```sql
CREATE TEMP TABLE tmp_table AS SELECT * FROM asset_datapoint WITH NO DATA;
```

Import the CSV files into this temp table:
```shell
COPY tmp_table FROM '/var/lib/postgresql/datapoints.csv' DELIMITER ',' CSV;
```

Remove values for assets that don't exist in the running system:
```sql
DELETE FROM tmp_table D WHERE NOT (D.entity_id IN (SELECT DISTINCT ID from ASSET));
```

Insert unique values into `ASSET_DATAPOINT` table:
```sql
INSERT INTO asset_datapoint SELECT * FROM tmp_table ON CONFLICT DO NOTHING;
```

Drop temp table:
```sql
DROP TABLE tmp_table;
```

#### Remove consoles that haven't registered for more than N days

:::note

**Following will require manager to be restarted**

:::

```sql
DELETE FROM asset a
WHERE a.asset_type = 'urn:openremote:asset:console' AND
    to_timestamp((a.attributes#>>'{consoleName, valueTimestamp}')::bigint /1000) < (current_timestamp - interval '30 days');
```

#### Count notifications with specific title sent to consoles (Android/iOS) in past N days

```sql
SELECT count(*)
FROM notification n
JOIN asset a ON a.id = n.target_id
WHERE n.message ->> 'title' = 'NOTIFICATION TITLE' AND 
    n.sent_on > (current_timestamp - interval '7 days') AND 
    a.attributes #>> '{consolePlatform, value}' LIKE 'Android%' AND
    n.acknowledged_on IS NOT null;
```

#### Count notifications with specific title sent to consoles (Android/iOS) and acknowledged by:

##### Closing/Dismissing
```sql
SELECT count(*)
FROM notification n
JOIN asset a ON a.id = n.target_id
WHERE n.message ->> 'title' = 'Kijk mee naar de proefbestrating op de Demer' AND
    n.acknowledged_on IS NOT null AND
    n.acknowledgement = 'CLOSED';
```

##### Clicking the notification
```sql
SELECT count(*)
FROM notification n
JOIN asset a ON a.id = n.target_id
WHERE n.message ->> 'title' = 'NOTIFICATION TITLE' AND
     n.acknowledged_on IS NOT null AND
     n.acknowledgement IS null;
```

##### Clicking a specific action button
```sql
select count(*)
FROM notification n
JOIN asset a ON a.id = n.target_id
WHERE n.message ->> 'title' = 'Kijk mee naar de proefbestrating op de Demer' AND
    n.acknowledged_on IS NOT null AND
    n.acknowledgement LIKE '%BUTTON TITLE%';
```



---

### Data migration

Sometimes it is desirable to bulk edit existing assets (add/remove attributes and/or configuration items) rather than wiping the DB and starting again.

DB migration scripts can be used to perform these migrations but also raw SQL can be used to make such alterations.

There are several DB functions included in the system to help with this task:

#### DB Functions
The DB functions and their arguments can be found in the code at:

https://github.com/openremote/core/blob/main/manager/src/main/resources/org/openremote/manager/setup/database

#### Examples

##### Add/Update meta items to specific attribute of asset(s)
```sql
SELECT a.id, ADD_UPDATE_META(a, 'newAttribute1',
    jsonb_build_object('meta1', false, 'meta2', 456, 'meta3', 'Some text'))
FROM asset a WHERE...;
```

##### Remove meta items from specific attribute of asset(s)
```sql
SELECT a.id, REMOVE_META(a, 'newAttribute1', 'meta2', 'meta3') FROM asset a WHERE...;
```

##### Remove attributes from specific asset(s)
```sql
SELECT a.id, REMOVE_ATTRIBUTES(a, 'oldAttribute1', 'oldAttribute2') FROM asset a WHERE...;
```

##### Add attribute to specific asset(s) (with meta items)
**Warning**: this will override any existing attribute data!
```sql
SELECT a.id, ADD_ATTRIBUTE(a, 'newAttribute2', 'GEO_JSONPoint', '1'::jsonb, now(),
    jsonb_build_object('meta1', true, 'meta2', 123))
FROM asset a WHERE...;
```

##### Add attribute to specific asset(s) (without meta items)
**Warning**: this will override any existing attribute data!
```sql
SELECT a.id, ADD_ATTRIBUTE(a, 'newAttribute1', 'GEO_JSONPoint', '1'::jsonb, now(), null)
FROM asset a WHERE...;
```

---

## Proxy
### SSH tunnel for proxy stats
HAProxy stats web page is only accessible on localhost in our default config, this can be tunnelled to your local machine to allow access at http://localhost:8404/stats:
```shell
ssh -L 8404:localhost:8404 <HOST>
```

---

## OpenRemote Manager
### Insert a different manager_config.json file
```shell
docker exec <PROJECT_NAME>-manager-1 mkdir -p /deployment/manager/app
docker cp ./manager_config.json <PROJECT_NAME>-manager-1:/deployment/manager/app/manager_config.json

# Make sure to restart the containers for applying the changes
```

### Insert an .mbtiles file for applying a different map
```shell
docker exec <PROJECT_NAME>-manager-1 mkdir -p /deployment/map
docker cp ./<FILE_NAME>.mbtiles <PROJECT_NAME>-manager-1:/deployment/map/mapdata.mbtiles

# Make sure to restart the containers for applying the changes
```

---

## Docker
### Cleaning up Docker images, containers, and volumes
Working with Docker might leave exited containers and untagged images. cleanup using (use with caution):
```shell
docker volume prune -a
docker image prune -a
```

### Restart exited containers (without using `docker compose up`)
If the containers are exited then they can be restarted using the `docker` command, the startup order is important:

* docker start `<PROJECT_NAME>-postgresql-1`
* docker start `<PROJECT_NAME>-keycloak-1`
* docker start `<PROJECT_NAME>-map-1` (only if there is a map container)
* docker start `<PROJECT_NAME>-manager-1`
* docker start `<PROJECT_NAME>-proxy-1`


### Using Docker Compose

Our services are configured as a stack of containers with Docker Compose.

Service images will be built automatically when they do not exist in the Docker engine image cache or when the `Dockerfile` for the service changes. **Docker Compose does not track changes to the files used in a service so when code changes are made you will need to manually force a build of the service**.

Here are a few useful Docker Compose commands:

* `docker compose -f <PROFILE> pull <SERVICE> <SERVICE>...` - Force pull requested services from Docker Hub, if no services specified then all services will be pulled (e.g. docker compose -f profile/manager.yml pull to pull all services)
* `docker compose -f <PROFILE> build <SERVICE> <SERVICE>...` - Build/Rebuild requested services, if no services specified then all services will be built
* `docker compose -f <PROFILE> up <SERVICE> <SERVICE>...` - Creates and starts requested services, if no services specified then all services will be created and started (also auto attaches to console output from each service use `-d` to not attach to the console output)
* `docker compose -f <PROFILE> up --build <SERVICE> <SERVICE>...` - Creates and starts requested services but also forces building the services first (useful if the source code has changed as Docker Compose will not be aware of this change and you would otherwise end up deploying 'stale' services)
* `docker compose -f <PROFILE> down <SERVICE> <SERVICE>...` - Stops and removes requested services, if no services specified then all services will be stopped and removed. Sometimes the shutdown doesn't work properly and you have to run `down` again to completely remove all containers and networks.

* When deploying profiles you can provide a project name to prefix the container names (by default Docker Compose will use the configuration profile's folder name); the project name can be specified with the -p argument using the CLI:

```shell
docker compose -p <your_project_name> -f <profile> -f <profile_override> up -d <service1> <service2> ...
```


---

## Shell
### Enabling bash auto-completion

You might want to install bash auto-completion for Docker commands. On OS X, install:

```shell
brew install bash-completion
```

Then add this to your `$HOME/.profile`:

```bash
if [ -f $(brew --prefix)/etc/bash_completion ]; then
. $(brew --prefix)/etc/bash_completion
fi
```

And link the completion-scripts from your local Docker install:

```shell
find /Applications/Docker.app \
-type f -name "*.bash-completion" \
-exec ln -s "{}" "$(brew --prefix)/etc/bash_completion.d/" \;
```
Start a new shell or source your profile to enable auto-completion.