---
title: 'Two ClickHouse Crashes Behind Five Pod Restarts'
published: 2026-11-16
description: 'Two replicas restarted for different reasons. One crash matched a known HTTP cleanup bug. The other remained an open planner investigation.'
image: ''
tags: [ClickHouse, Kubernetes, Debugging, Replication, C++]
category: 'Coding'
draft: false
lang: 'en'
slug: clickhouse-two-crashes-five-pod-restarts
---

The report said that two ClickHouse pods restarted overnight. The alert named a read-only replica. The first task was to find what stopped each process.

A pod is a group of containers that Kubernetes runs together. A shard stores one portion of a table. A replica stores a copy of that portion. The two affected pods held the two replicas of the same shard.

The investigation found five container restarts across those two pods. One process crashed in the query planner. The other crashed when an HTTP timeout escaped from C++ cleanup code. Three more restarts followed during recovery.

The HTTP crash matched a known upstream bug with a fix on the `25.8` branch. The planner crash remained unresolved. Each crash needed its own explanation.

This investigation took place on November 16, 2026. The cluster ran a fork of ClickHouse `25.8.11.66`. Replica labels and table names below are anonymous. Error names, measured counts, and function names remain unchanged.

## Count the restarts before reading the last exit

Kubernetes retained the latest termination record for each container. Replica B showed exit code `139`, which indicated termination by `SIGSEGV`. That signal reports an invalid memory access.

Replica A looked different. Its latest container exited with code `0` and reason `Completed`. That record described only the last restart. It did not explain the first crash.

Historical Prometheus counters supplied the missing count. Replica A increased from nine restarts to thirteen. Replica B increased from ten to eleven. The other ten data pods did not restart during the same window.

The server logs then supplied this sequence. A health probe asks whether a container responds. `SIGTERM` asks a process to stop.

Times use UTC on November 15, 2026. Replica A was the pod with four restarts.

| Time | Replica | Event |
| --- | --- | --- |
| 15:18:35 | A | The query planner received `SIGSEGV` during Kafka ingestion. |
| 15:19:07 | A | ClickHouse started again. |
| 15:24:25 | A | A Keeper request timed out and its session expired. |
| 15:25:15 | B | An HTTP timeout escaped a connection destructor and terminated ClickHouse. |
| 15:28:22 | A | ClickHouse received `SIGTERM` after failed health probes. |
| 16:02:29 | A | ClickHouse started again after a long interruption. |
| 16:05:20 | A | ClickHouse received another `SIGTERM` during recovery. |
| 16:06:41 | A | ClickHouse started again. |
| 16:07:05 | A | The server started reporting `No thread available`. |
| 16:08:09 | A | ClickHouse received `SIGTERM` with 4,092 outstanding connections. |
| 16:08:17 | A | ClickHouse started again. |

Prometheus samples and server clocks did not align perfectly. The table uses server log times. Counter transitions established the number of restarts, rather than the exact second of each process exit.

These commands expose the latest container record and the preceding container log. Replace `<namespace>` and `<pod>` with the affected namespace and pod. Keep `clickhouse` only if that is the container name in your deployment.

```bash
kubectl -n <namespace> get pod <pod> -o json
kubectl -n <namespace> logs <pod> -c clickhouse --previous --timestamps
```

The second command returns the immediately preceding container log. It does not return every earlier container log. The retained server log on the data volume exposed Replica A's first crash after later restarts replaced that history.

## The first crash happened inside the planner

A planner turns a query into execution steps. A materialized view processes inserted data through a stored query. Replica A crashed while ClickHouse planned such a query in a Kafka worker.

The fatal log recorded an invalid write address. Its stack contained this sequence, with some intermediate frames omitted:

```text
PlannerActionsVisitorImpl::visitImpl
PlannerActionsVisitor::visit
buildActionsDAGFromExpressionNode
buildExpressionAnalysisResult
Planner::buildPlanForQueryNode
InterpreterSelectQueryAnalyzer::buildQueryPipeline
ExecutingInnerQueryFromViewTransform::onConsume
StorageKafka::threadFunc
```

The [Kafka worker source](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/Kafka/StorageKafka.cpp#L555-L591) connects ingestion to dependent views. The [planner source](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Planner/PlannerActionsVisitor.cpp#L722-L740) contains the function at the top of the stack. I matched the relevant code to the build commit recorded in the fatal log.

That evidence located the crash in the planner during Kafka ingestion. It did not identify the expression that triggered it. The fatal record contained no query ID for the worker. A query ID identifies one query execution.

The investigation did not establish an exact match to a community report for this crash. Several reports named planner functions, but a shared function name did not prove a shared defect. A core dump, a saved image of process memory, or a reproducible query was still needed.

## The second crash happened during HTTP cleanup

Replica B failed about seven minutes later. Its error looked like a network timeout at first. The fatal stack showed why that error stopped the whole server.

A destructor runs cleanup when an object is destroyed. The failing destructor belonged to a pooled HTTP connection. A connection pool keeps connections for later reuse.

The fatal log named an uncaught `Poco::TimeoutException`. An exception reports an error through C++ control flow. The stack included these functions:

```text
SocketImpl::receiveBytes
HTTPSession::receive
HTTPChunkedStreamBuf::readFromDevice
EndpointConnectionPool<HTTPClientSession>::PooledConnection::~PooledConnection
ReadBufferFromSessionResponse::~ReadBufferFromSessionResponse
ReadWriteBufferFromHTTP::~ReadWriteBufferFromHTTP
DataPartsExchange::Fetcher::fetchSelectedPart
StorageReplicatedMergeTree::fetchPart
```

The connection destructor asked whether the response body was complete. For a chunked response, HTTP sends the body in separate pieces. The completion test performed another socket read. That read timed out.

The [affected implementation](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/base/poco/Net/src/HTTPChunkedStream.cpp#L143-L159) caught one exception type:

```cpp
try
{
    readFromDevice(nullptr, 0);
}
catch (Poco::Net::MessageException &)
{
    return false;
}
```

`Poco::TimeoutException` was outside that catch. The [connection destructor](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Common/HTTPConnectionPool.cpp#L439-L473) also lacked a guard around this call. The timeout escaped the destructor, and C++ called `std::terminate`.

The logs first recorded `SIGABRT`, which requests process termination. They then recorded `SIGSEGV`. Kubernetes recorded the final exit code as `139`. The final signal alone did not explain the original failure.

Replication errors on Replica B began around Replica A's first crash. They included incomplete responses, refused connections, and later timeouts. That sequence supported a possible connection between the failures. It did not prove the exact network cause of the fatal timeout.

## The HTTP crash matched a known upstream bug

[Community issue #91839](https://github.com/ClickHouse/ClickHouse/issues/91839) contained the same timeout, connection destructor, and replication-fetch stack. This was a much closer match than another report that only mentioned exit code `139`. The call path and exception type matched together.

Upstream fixed the failure in [PR #88668](https://github.com/ClickHouse/ClickHouse/pull/88668). The patch made the completion test `noexcept` and caught all exceptions from the final read. `noexcept` declares that a function does not let exceptions escape.

The [25.8 backport, PR #88732](https://github.com/ClickHouse/ClickHouse/pull/88732), carried that fix to the release branch. I traced the backport through the release tags. The first `25.8` release tag that contained it was [25.8.12.129-lts](https://github.com/ClickHouse/ClickHouse/releases/tag/v25.8.12.129-lts).

The [released source](https://github.com/ClickHouse/ClickHouse/blob/v25.8.12.129-lts/base/poco/Net/src/HTTPChunkedStream.cpp#L143-L159) used `catch (...)` and returned `false` when the final read failed. The deployed fork still used the narrower catch. Its version string did not replace that source comparison.

This established a specific fix for Replica B's crash. It did not establish a fix for Replica A's planner crash. I did not test a replacement binary against the original workload during this investigation.

## Recovery reached a separate connection limit

Replica A restarted three more times after its planner crash. The server recorded Keeper session failures and connection errors during recovery. Keeper stores coordination records for replicated tables.

The last recovery attempt exposed another failure. The server logged 13,295 `No thread available` errors. At shutdown, it reported 4,092 outstanding connections. The effective `max_connections` value was `4096`.

In this version, the [Poco server pool](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/programs/server/Server.cpp#L1213-L1220) used `max_connections` as its thread capacity. A thread is one path of execution inside a process. The [pool threw `NoThreadAvailableException`](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/base/poco/Foundation/src/ThreadPool.cpp#L451-L480) when every thread was busy and capacity was exhausted.

The separate `max_thread_pool_size` value was `10000`. That value controlled a different pool. Raising it alone did not change the Poco pool's limit.

This explained the thread errors in the final recovery attempt. It did not explain every earlier recovery stall. Failed health probes and later `SIGTERM` records supported restarts triggered by those probes. Node logs were unavailable, so the exact sender of each signal remained unconfirmed.

Memory evidence pointed elsewhere. Both pods recorded zero OOM events during the window. OOM means that the system ran out of memory.

A memory working set estimates memory in active use. Their largest sampled working sets were about 229 GiB and 198 GiB, against 680 GiB limits. Those values stayed below the container limits in the captured samples.

Those samples did not capture every instant. The fatal logs supplied stronger evidence for the two original crashes. Neither crash required an OOM explanation.

## The read-only alert described a recovery failure

Replica A later started with two read-only tables. Both failed initialization with `TOO_MANY_UNEXPECTED_DATA_PARTS`. A part stores a batch of rows and related files.

The local parts differed from the records in Keeper. One table had 915 uncovered unexpected parts with 15,033,742 rows. The other had 515 such parts with 29,412,113 rows. ClickHouse refused to initialize those replicas.

The [startup safety test](https://github.com/ClickHouse/ClickHouse/blob/v25.8.11.66-lts/src/Storages/StorageReplicatedMergeTree.cpp#L1938-L1970) explained that refusal. The available evidence did not prove why the two sets differed. The error alone did not prove disk corruption or data loss.

Historical query records showed that operators dropped and recreated the two local tables around 17:15 and 17:24 UTC. They also attached the corresponding Kafka tables. The read-only alert ended around that recovery period.

These were recorded recovery actions, not a general repair procedure. This investigation did not prove that the peer contained every row from the deleted local parts. A healthy replica count did not establish data preservation.

At the final inspection, all twelve data pods answered. All 492 replicated-table entries had both replicas active. None were read-only, and none had expired sessions. The largest observed replication delay was two seconds.

## Turn each finding into a separate follow-up

The evidence supported three engineering tasks. Each task addressed a different failure path. Each task also needed its own evidence before a rollout:

1. Apply the upstream HTTP timeout fix in a tested build of the fork.
2. Obtain a core dump or a reproducible query for the Kafka planner crash.
3. Limit simultaneous client reconnects and review health probes during recovery.

The HTTP patch provided a concrete starting point. The planner crash still required its own evidence. Connection limits also needed review because the final recovery attempt exhausted a separate server pool.

For another incident, count historical restarts before trusting the latest container record. Read the first fatal event before interpreting the final exit code. Match the source to the running binary before assigning an upstream fix.
