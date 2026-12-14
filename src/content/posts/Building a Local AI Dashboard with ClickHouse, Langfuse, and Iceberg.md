---
title: 'Building a Local AI Dashboard with ClickHouse, Langfuse, and Iceberg'
published: 2026-12-14
description: 'I built Mini AI Observability to replay Codex and DeepSeek Harness sessions on my Mac. Here is how I store recent work, inspect a turn, and archive older records.'
tags: [AI, ClickHouse, Langfuse, Iceberg]
category: 'Coding'
draft: false
lang: 'en'
slug: mini-ai-observability
---

I built Mini AI Observability to see how I use Codex and DeepSeek Harness on my Mac. I wanted to start with a week of activity, pick a project, and follow one request down to a slow tool call.

Both assistants already write session files. A session holds a conversation and the work behind it. Reading those files let me explore earlier sessions without changing either assistant or sending requests through a new service.

The dashboard runs on an Apple Silicon Mac. ClickHouse stores the original records. I run open-source Langfuse in Docker to inspect individual requests. Apache Iceberg gives me a place to keep older records on the same disk.

![The dashboard shows seven days of sample activity, recent sessions, and token totals for four projects.](/images/mini-ai-observability/overview.png)

The [dashboard above](/images/mini-ai-observability/overview.png) uses sample data and fictional prices. A token is a unit of text. The chart shows when each assistant used tokens. The project list tells me where to start looking. The demo needs no model account or paid service.

## From a project to a single request

I opened the first Codex session in the demo, “Refactor the streaming parser.” It took 128 seconds. I wanted to know how much of that time the assistant spent waiting for tests.

![The graph splits after Read file. A test agent runs while the main assistant drafts a patch. The timeline shows both branches.](/images/mini-ai-observability/replay.png)

I built the [replay view](/images/mini-ai-observability/replay.png) with React and Three.js. Each point represents a step. The lines connect each step to its parent. Selecting a step opens its details beside the graph.

At 24 seconds, one assistant started drafting a patch. A second assistant started testing at the same time. The draft finished at 56 seconds. The tests ended at 68 seconds, just as the assistant started applying the patch.

The test branch took 44 seconds. Only 12 of those seconds came after the draft was ready. I use the graph to find related steps and the timeline to see where they overlap. Replay never runs a command again.

## How the pieces fit on one Mac

I kept the file reader on the Mac and put the database services in Docker. The reader can use macOS Keychain. The containers never need access to my assistant folders.

![A Go service reads local session files and serves the browser. It keeps an index in SQLite and sends encrypted records to ClickHouse. Langfuse and Iceberg are optional.](/images/mini-ai-observability/architecture.svg)

The solid lines in the [architecture diagram](/images/mini-ai-observability/architecture.svg) show the parts I use every day. The dashed lines show the optional paths for inspection and storage.

I built the collector in Go. It reads Codex files under `~/.codex` and DeepSeek Harness files under `~/.dsh` by default. It turns each format into a common set of events. An event records one action, such as a model reply or a tool call.

I package the React dashboard inside the same Go program. The browser requests data through a local API, a set of calls to the Go service. The browser never needs database credentials. I can change where a record lives without changing the replay page.

## Why I use both ClickHouse and SQLite

Langfuse already uses ClickHouse for traces. ClickHouse can also read my archive files. That let me use one server with two databases and separate users. The collector writes to the `observability` database. Langfuse has its own database, `langfuse`. I can stop Langfuse and keep collecting sessions.

The collector encrypts the original text before it writes a row to `observability.personal_events`. The key lives in macOS Keychain. ClickHouse can still read the time, assistant name, event type, and token counts.

What happens if ClickHouse accepts a batch and the collector stops before it saves its place? The collector reads the same lines again. It derives the same record ID from the session, the position in the file, and the original line.

I used [ReplacingMergeTree](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/replacingmergetree) with `ORDER BY record_id`. This ClickHouse engine removes duplicate IDs as it merges data in the background. Two rows with different IDs can still describe the same work.

For example, one Codex record in my tests described a call that used 120 tokens. A later record reported 225 tokens for the entire session. Adding the two gives 345. The collector uses the earlier count to work out that the second report adds 105 tokens.

SQLite holds a checkpoint, a record of where the collector can resume. The collector saves it after ClickHouse accepts all the rows for that update. The encrypted checkpoint includes the current event IDs, short previews, and hourly totals.

The dashboard reads those totals for its charts. Replay uses the ordered events and previews. When I select `Reveal original`, the service looks up the record ID. It reads the encrypted record through ClickHouse and decrypts it on my Mac.

## How a session appears in Langfuse

Once I find a session in the dashboard, I can inspect a turn in Langfuse. A turn groups a request with its steps.

A trace shows the work behind one request. I use the [Langfuse data model](https://langfuse.com/docs/observability/data-model) to keep the links between requests and individual steps.

| In the dashboard | In Langfuse |
| --- | --- |
| One conversation | A session that groups related traces |
| One turn | A trace that shows the work for that request |
| One model call or tool call | A timed step within the trace, called a span |

The collector sends these spans to `/api/public/otel/v1/traces` on my local Langfuse server. It uses the OpenTelemetry format. Each span carries a start time and an end time. A child span also carries the ID of its parent.

For a model call, I send the model name and available token counts. Cached input is text that the model can reuse. The collector uses local prices for regular input, cached input, and output. When it knows all three costs, it sends the estimate with the call. I keep subscription fees separate from these estimates.

In Lightweight mode, I start Langfuse from a session when I want to inspect it. In Full mode, the collector sends new activity automatically. I can select older sessions separately. Docker Compose starts the Langfuse web service and worker with PostgreSQL, Redis, and MinIO.

SQLite keeps track of pending uploads. After an interruption, the collector asks Langfuse which spans arrived and sends only the missing ones. This lets me retry a long session without sending every step again.

Both modes use short previews by default. The collector tries to hide secrets, but it can miss sensitive text. If I explicitly export originals, Langfuse stores readable copies.

## How I built tiered storage with Iceberg

Tiered storage moves records as they age. I keep recent records in the main ClickHouse table. Older records can move to local Iceberg tables. The archive stays off until I enable it.

For my test, I chose a 30-day cutoff. A session can start in October and continue in December, so I apply the cutoff to each event. One conversation can span both locations. SQLite records which one holds each original.

I use the [IcebergLocal engine in ClickHouse](https://clickhouse.com/docs/reference/engines/table-engines/integrations/iceberg) to write each batch to a new directory. Iceberg tracks the files that belong to the table. Parquet files hold the encrypted records. This setup needs no cloud storage or separate catalog service.

I need a readable copy at every step of the transfer. To compare two records, I use a fingerprint, a short value that represents their contents. I can compute it from the encrypted data.

1. The collector records the new directory in SQLite and keeps the original rows in ClickHouse.
2. ClickHouse writes up to 1,024 records to a new Iceberg table.
3. The collector reads the table back. It compares the record IDs, the lengths of the encrypted records, and fingerprints that cover all 16 fields.
4. If every record matches, the collector updates all the locations in SQLite in one operation. It then removes the matching rows from the main table.

## What happens if the transfer stops halfway?

I tested the transfer with two sample sessions in a separate Docker container. The Codex session had two old records and two recent ones. The DeepSeek Harness session had two old records.

I used this query to count the records left in the main table. `FINAL` asks ClickHouse to apply its duplicate removal rules while it reads the rows.

```sql
SELECT assistant, count() AS rows_in_main
FROM observability.personal_events FINAL
GROUP BY assistant
ORDER BY assistant;
```

I simulated a failure just after ClickHouse wrote the Iceberg files. The collector still pointed to the original rows. On restart, it discarded the unfinished copy and tried again. I compared the SQL results with the active record count from the archive index.

| Stage | Codex in main | Harness in main | Total in Iceberg |
| --- | ---: | ---: | ---: |
| Before the move | 4 | 2 | 0 |
| After the interruption | 4 | 2 | 0 |
| After recovery | 2 | 0 | 4 |

I restarted ClickHouse and opened the Codex session again. All four events appeared in the same order. The two older events accounted for 512 tokens. The recent pair added 12. The dashboard still showed 524 tokens.

I also deleted the Codex session. Both sessions shared one Iceberg table, so the collector first copied the two remaining Harness records into a new table. It then removed the old directory. I opened the surviving session and read its original message.

## What I keep after a session ends

Moving records to Iceberg does not extend their lifetime. By default, the app keeps 365 days of replay. The hourly totals have no expiration date. I can change both periods in the dashboard.

Langfuse copies expire 30 days after sync by default. MinIO stores the raw uploads that Langfuse receives. A single upload can contain several sessions, so deleting a trace can leave that file in place until its own expiration date.

The archive and the main table both live on my Mac. I still need a separate backup if the disk fails.

For a question about last year’s token use, the hourly totals are enough. To find the exact command that failed, I need the original record. That difference is why I gave summaries, replay, and trace copies separate lifetimes.
