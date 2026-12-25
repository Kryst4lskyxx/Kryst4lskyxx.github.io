---
title: 'Why a ClickHouse Backup Failed After a Lightweight Delete'
published: 2026-12-25
description: 'A backup test passed with 19 rows. I reloaded the table and the same test failed. A stale entry in checksums.txt explained both results.'
image: ''
tags: [ClickHouse, Debugging, Backups, Projections]
category: 'Coding'
draft: false
lang: 'en'
slug: clickhouse-backup-broken-projection
---

I ran the same backup test twice on a table with 19 visible rows. ClickHouse returned `BACKUP_CREATED` the first time. The second time, it said that `primary.idx` was empty.

Between tests, I unloaded the table and loaded it again. The row count stayed at 19.

I built this example after a full backup failed on a cluster. The backup log pointed to an empty file. An earlier error said that the entire directory was missing.

A lightweight delete explained both messages. This kind of delete marks rows that queries must skip. In our build, ClickHouse removed a directory but kept its name in a list of files. The next load exposed the mismatch.

## One failure became twelve

The original table spanned 12 shards. A shard holds a portion of a table. We stored two copies of each shard, called replicas. We backed up one replica per shard.

About a minute after the job started, one server reported ClickHouse error `228`, `BAD_SIZE_OF_FILE_IN_DATA_PART`. The other eleven servers kept working. Airflow, the job scheduler, reported the failure 13 hours later when the last server finished.

Airflow retried the entire table. The retry took about a minute.

| Attempt | Affected shard | Other eleven shards |
| --- | --- | --- |
| First | `228`, index file reported empty | `BACKUP_CREATED` |
| Retry | `228`, same file | `598`, `BACKUP_ALREADY_EXISTS` |

The retry reused the same destinations. ClickHouse [refused to overwrite the existing backups](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Backups/BackupImpl.cpp#L573-L590). The first attempt told me which server to investigate.

## What was missing on disk?

The path in the first error ended in `.proj/primary.idx`. A projection stores data in another layout for faster queries. This one stored totals that ClickHouse calculated in advance.

ClickHouse stores a batch of rows in a directory called a part. A projection can have its own directory inside that part. The table definition tells ClickHouse how to build the projection. Each part can have a different set of projection files.

We recently added two shards. Did someone forget to create the projections there? I compared the 38 tables in the backup across all 24 servers. Every server listed the same ten definitions in `system.projections`.

Then I looked at [`system.projection_parts`](https://clickhouse.com/docs/reference/system-tables/projection_parts). It records the state of each projection within a part. I looked for broken entries on each replica. I use the names `events` and `sessions` here to keep the tables anonymous. Each partition holds one day of data.

This read-only query shows the first part of each stored error. Run it on each replica with the names and date for your table.

```sql
SELECT
    hostName() AS replica,
    table,
    parent_name,
    name AS projection_name,
    exception_code,
    splitByString('Stacktrace:', exception)[1] AS reason
FROM system.projection_parts
WHERE database = 'analytics'
  AND table IN ('events', 'sessions')
  AND partition_id = '20261220'
  AND active
  AND is_broken
ORDER BY table, parent_name, name
LIMIT 20
SETTINGS
    max_memory_usage = 1073741824,
    max_execution_time = 15,
    timeout_before_checking_execution_speed = 0,
    max_estimated_execution_time = 30,
    max_rows_to_read = 1000000,
    max_bytes_to_read = 1073741824,
    max_result_rows = 100,
    max_threads = 2,
    use_query_cache = 0;
```

Only one of the two new shards reported broken projections. The original ten shards reported none. Both replicas named the same four parent parts in the December 20 partition. The backup failed on `events`. This comparison uncovered the same problem in `sessions`.

| Table | Affected parent parts | Projections per affected part | Broken entries per replica |
| --- | ---: | ---: | ---: |
| `events` | 2 | 2 | 4 |
| `sessions` | 2 | 3 | 6 |

Every broken entry carried error `226`, `NO_FILE_IN_DATA_PART`. ClickHouse recorded that the projection directory was missing when it loaded the part. Switching replicas offered no way around the error.

## Why did an absent directory look like an empty file?

A checksum helps ClickHouse detect changes to a file. Each part has a `checksums.txt` file. It also lists the projection directories that belong to that part.

Both replicas reported the same row counts and checksums for the four parent parts. I wanted to know how both copies ended up with the same missing directories.

The cluster ran a custom build of ClickHouse `25.8.11.66`. I compared the source files for this failure with the public release. The code matched.

A mutation changes data that ClickHouse already stored. I traced the four parts through `system.query_log`, `system.mutations`, and `system.part_log`.

### December 21 · ClickHouse dropped the projection files

Both tables used `lightweight_mutation_projection_mode = 'drop'`. After a delete, the old totals can still include the deleted rows. With this setting, ClickHouse leaves the old projection out of the changed part.

The query log showed a delete on each table. Later, `APPLY PATCHES` wrote the pending changes into the base parts. For all four parts, `system.part_log` recorded `ProfileEvents['MutationSomePartColumns'] = 1`. ClickHouse rewrote only some columns.

On that path, ClickHouse [skipped the projection directories](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/MutateTask.cpp#L2609-L2643) but [copied the old checksums](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/MutateTask.cpp#L1978-L1982). The new part still listed a directory that it no longer contained. The [initial load](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/MutateTask.cpp#L1117-L1119) skipped the consistency check.

### December 23 · ClickHouse read the list again

Another `APPLY PATCHES` ran on the affected shard. This time the four parts needed no row changes. The part log showed `read_rows = 0` and `ProfileEvents['MutationUntouchedParts'] = 1`.

ClickHouse [cloned each unchanged part](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/MutateTask.cpp#L2383-L2428) and [loaded it with consistency checks enabled](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/MergeTreeData.cpp#L8566-L8571). The stored error included both `MutateTask::prepare` and `cloneAndLoadDataPart`. That gave me the link between the part log and the missing directory.

The [projection loader](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/IMergeTreeDataPart.cpp#L1016-L1024) found the directory name in the checksum list. The directory was missing on disk. It registered the projection as broken and saved error `226`.

### December 24 · The backup looked for the index

The [backup code](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/MergeTreeData.cpp#L6386-L6392) checked each part and its projections. The [index check](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/MergeTree/IMergeTreeDataPart.cpp#L2277-L2296) used the same error for two cases. Either the file was missing or it contained zero bytes.

That explained the word *empty*. With the whole directory missing, the index file was missing too.

## A test with 20 rows

I adapted the [upstream regression test](https://github.com/ClickHouse/ClickHouse/pull/106273) to compare two backup attempts around a reload. I used ClickHouse Local `26.4.1.1063`. This test isolates the reload step on a different version.

Run this example in a shell with `clickhouse local`. It creates a temporary database and deletes one generated row. `TO Null` runs the backup code and discards the output. There is nothing to restore from this test.

The local test uses `DETACH` and `ATTACH` to make ClickHouse read the part again. On the cluster, cloning the part triggered that read. The final command fails on the affected build.

```bash
clickhouse local --multiquery <<'SQL'
SET max_threads = 2;
SET lightweight_deletes_sync = 2;
SET mutations_sync = 2;
SET optimize_use_projections = 0;

CREATE DATABASE lab ENGINE = Atomic;
CREATE TABLE lab.events
(
    id UInt64,
    bucket UInt8,
    PROJECTION by_bucket (SELECT bucket, count() GROUP BY bucket)
)
ENGINE = MergeTree
ORDER BY id
SETTINGS min_bytes_for_wide_part = 0,
         min_rows_for_wide_part = 0,
         lightweight_mutation_projection_mode = 'drop';

INSERT INTO lab.events
SELECT number, number % 2 FROM numbers(20);

CREATE VIEW lab.part_state AS
SELECT
    (SELECT count() FROM lab.events) AS visible,
    count() AS entries,
    countIf(is_broken) AS broken,
    max(exception_code) AS code
FROM system.projection_parts
WHERE database = 'lab' AND table = 'events' AND active;

SELECT 'insert', * FROM lab.part_state;
DELETE FROM lab.events WHERE id = 19;
SELECT 'delete', * FROM lab.part_state;

BACKUP TABLE lab.events TO Null;

DETACH TABLE lab.events;
ATTACH TABLE lab.events;
SELECT 'reload', * FROM lab.part_state;
BACKUP TABLE lab.events TO Null;
SQL
```

Here is what I measured. The entry count comes from `system.projection_parts`. I disabled projection use for the row count.

| Step | Visible rows | Projection entries | Broken entries | Backup result |
| --- | ---: | ---: | ---: | --- |
| Insert | 20 | 1 | 0 | No test |
| Delete one row | 19 | 0 | 0 | `BACKUP_CREATED` |
| Reload the table | 19 | 1 | 1 | Error `228` |

The last command failed as expected. The view reported `226` immediately before it. The projection entry came back because the loader found its name in `checksums.txt`. The files never came back.

## How to test a repair

Upstream [PR #106273](https://github.com/ClickHouse/ClickHouse/pull/106273) removes the old checksum entry when ClickHouse skips a projection directory and builds no replacement. I found no such cleanup in the deployed build.

For the existing parts, I considered [`CLEAR PROJECTION`](https://clickhouse.com/docs/reference/statements/alter/projection#clear-projection) on the affected partition. It keeps the projection definition but removes the stored projection data. It also clears healthy copies in that partition. Queries can slow down while they read the base data.

I also looked at `MATERIALIZE PROJECTION`, which builds missing projection data. All four affected parts still had a delete mask. This column, `_row_exists`, tells ClickHouse which rows to skip.

Those parts used the Wide format, which stores columns in separate files. [PR #111809](https://github.com/ClickHouse/ClickHouse/pull/111809) describes a second bug in this case. A partial rewrite can leave the mask out of the data used to rebuild a projection. The new totals can then include deleted rows.

That gives the example a useful test for any proposed repair. The projection counts even IDs in bucket 0 and odd IDs in bucket 1. After deleting row 19, I expect ten even IDs and nine odd IDs.

On a test copy, compare the totals from the base table with those from the rebuilt projection. The [`projections` field in the query log](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Interpreters/QueryLog.cpp#L92) tells me whether the query used the projection. Two identical counts tell me little if both queries read the base table.

After a repair on the test copy, reload the table. Look for broken entries again. Run a full backup to a fresh destination. Restore it on a separate test server. Compare the restored totals with the original counts.

Our Airflow job retried all twelve shards together. Keep the eleven successful backups. If your tool can retry one shard, retry the failed shard separately. If it retries the entire table, give the new run a fresh destination.

An incremental backup saves changes since an earlier backup. Before the next incremental run, make sure that each shard points to its own successful full backup. I did not run a repair or a restore on the production cluster.

I now read two numbers together in `system.projection_parts`. In the local test, zero broken entries looked reassuring. Zero total entries explained why. ClickHouse had nothing to flag until it read the checksum list again.
