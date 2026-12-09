---
title: 'When Linux Counted Writes That Had Already Finished'
published: 2026-11-30
updated: 2026-12-09
description: 'One HDFS worker reported 24.6 GiB in writeback. A sample of 131,072 memory pages told a different story and pointed to an Ubuntu kernel bug.'
tags: [Linux, HDFS, Spark, Debugging, Storage]
category: 'Coding'
draft: false
lang: 'en'
slug: linux-writeback-counter-hdfs
---

An hourly Spark job ran 150 tasks to count rows. The first 131 finished. All 19 remaining tasks ran on one worker. When Spark ran those same tasks on five other workers, every one finished. What was different about the first machine?

That worker also stored data for HDFS, the Hadoop Distributed File System. Both Spark and HDFS had threads waiting inside `balance_dirty_pages`. This Linux function slows writers when too much changed data still needs to reach storage. The worker had about 141 GiB of memory available. I wanted to know what Linux was waiting to write.

## One count, two ways to measure it

Linux tracks memory in units called pages. A dirty page holds data that changed in memory. Writeback starts when Linux sends that data to storage. Linux counts pages in writeback until the writes finish.

These read-only commands show the kernel version, the memory counters, and the page size on a Linux worker.

```sh
uname -r
grep -E '^(MemAvailable|Dirty|Writeback):' /proc/meminfo
grep -E '^(nr_writeback|nr_dirty_threshold) ' /proc/vmstat
getconf PAGESIZE
```

Each page on this worker held 4,096 bytes. In one reading, `nr_writeback` stood at 6,452,734 pages, about 24.6 GiB. Linux set the upper limit for dirty pages at 6,420,347 pages. The writeback count alone exceeded it, even before Linux added the dirty pages still waiting for a write.

Three minutes later, I sampled 131,072 pages from across physical memory. Linux exposes a flag for each page in `/proc/kpageflags`. Bit 8 marks a page as currently in writeback. Zero pages in the sample carried that flag. [Linux page flag reference](https://docs.kernel.org/admin-guide/mm/pagemap.html)

A sample can miss a write. Taken literally, the counter put about one in eight pages on this worker in writeback. Finding zero in a sample that large led me to investigate the counter itself.

## How a counting error slowed real writes

All six workers ran Ubuntu kernel `4.15.0-142-generic`. The Ubuntu kernel team documented a matching problem in bug 1926081. Ubuntu had brought an earlier change to memory accounting into this kernel series. A follow-up fix was missing from the affected builds. [Ubuntu kernel team report](https://lists.ubuntu.com/archives/kernel-team/2021-April/119661.html)

The bug depended on timing. Linux adds to a counter when a write starts and subtracts when it finishes. A signal that a write finished can interrupt the update for a new write. In the affected code, Linux can lose the subtraction. The disk finishes the work, but the count stays high. [Original Linux fix](https://github.com/torvalds/linux/commit/c3cc39118c3610eb6ab4711bc624af7fc48a35fe)

That count also controls how long Linux makes writers wait. When the count grows high enough, a Spark task writing a local file can slow down. So can the HDFS process writing a block on the same machine. That explained why two programs waited in the same kernel function. [Linux writeback code](https://github.com/torvalds/linux/blob/v4.15/mm/page-writeback.c#L1493-L1515)

## What the short trial showed

During a retry, I temporarily raised the writeback limit on that worker to 32 GiB. The change affected every writer on the host. An automatic memory guard restored the original limit after 40 seconds.

Spark had finished 139 of 150 tasks when the trial started. It still showed 139 after the original limit returned. Several minutes later, it reached 146. That timing left the benefit of the trial uncertain.

The retry eventually finished the counting stage. Writing the output to HDFS was a separate stage, and it still failed. Airflow recorded the third and final attempt as failed. The task that loads the result into ClickHouse never started.

## What a reboot can fix

A reboot clears the in-memory counter. If the worker boots the same kernel, the counting error can return under load. The durable repair for this bug is a kernel that includes the fix. Ubuntu lists the fix in the changelog for kernel `4.15.0-144.148` for Ubuntu 18.04 (Bionic). [Ubuntu kernel changelog](https://lists.ubuntu.com/archives/bionic-changes/2021-May/033846.html)

The slow worker also had a separate HDFS problem. A NameNode tracks where HDFS stores copies of each block. The active NameNode saw the worker. The standby lost contact with it. By the end of the investigation, the active NameNode also reported 19 missing blocks across the cluster. The cause of those missing blocks remained open.

We left the worker online with its original kernel. The repair plan called for letting its jobs finish and making sure that healthy block copies existed elsewhere before the reboot.

After a patched reboot, two tests answer different questions. Writing a new file to HDFS and reading it back tests the storage path. A fresh block report from the worker tells each NameNode which blocks it holds. A successful repair still needed evidence from both tests.

## December 9 follow-up

On December 9, two HDFS workers reported 24 GiB and 22 GiB in writeback. The second worker ran Ubuntu 16.04.7. Its two HDFS drives together reported only about 9 MiB in writeback. During the slowdown, each worker wrote about 1 MiB per second to disk.

Both workers rebooted into the same kernel, `4.15.0-142-generic`. The first worker then reported about 5 MiB in writeback, and the second reported about 7 MiB. Neither worker reported any blocked tasks, and HDFS writes resumed on both. Those readings fit the counting error. Because both workers still ran the affected kernel, the error can return.
