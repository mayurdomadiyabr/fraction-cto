---
title: 'Your busiest table hit 100M rows. Partition, archive, or leave it?'
slug: table-hit-100m-rows-partition-or-archive
date: '2026-12-09T03:27:13.867Z'
category: Decisions
excerpt: >-
  Row count is not the trigger everyone treats it as. The real question is
  whether you ever need to remove old rows, and how cheaply.
description: >-
  Your biggest Postgres table is huge. When partitioning pays off, when
  archiving is enough, and when a well-indexed table is just fine.
author: The founder of Fraction
readTime: 5
draft: false
---

Someone runs a count on your biggest table and it comes back with eight zeroes. The group chat lights up. "We need to partition this." Maybe. More likely you need to answer a simpler question first: do you ever need to delete old rows from this table, and is it slow for a reason that row count alone explains?

Short answer. If you have a time-based retention or archival need, range-partition by time so you can detach and drop old data cheaply. If you do not, a well-indexed table at 100 million rows is often fine for years, and partitioning adds operational weight you will carry forever. Reach for partitioning to make deletion cheap, not because a number crossed a threshold.

## Row count is not the trigger

The instinct that "big table equals partition" is wrong often enough to be expensive. A 500-million-row table with the right B-tree index and no need to purge history can serve point lookups and narrow range scans quickly for a long time. The thing that actually hurts is rarely the row count. It is one of three specific problems, and each has its own fix.

So before you redesign storage, find out which problem you have. Partitioning solves one of them well and the other two barely at all.

## The three problems people conflate

### Problem one: queries got slow

If a query is slow, the first move is almost never partitioning. It is reading the plan and fixing the index or the query. I have written before about [adding a cache versus fixing the query](/post-your-app-is-slow-add-a-cache-or-fix-the-query) and about the [index, replica, or shard decision](/post-database-index-replica-shard); partitioning sits past both of those. It only speeds up queries when the planner can prune whole partitions because your filter matches the partition key. A time-range dashboard benefits. A full-table scan, or a query on a different column, does not.

### Problem two: deleting old data is painful

This is the real case for partitioning. Plain deletes on a large table leave dead tuples that vacuum has to clean up, and the bigger the table, the longer that grind takes. With range partitions by time, removing a hundred million old rows is a detach-and-drop that completes almost instantly, no matter how many rows sit in the partition. If you have a retention policy - keep 13 months of events, drop the rest - this alone justifies the design.

### Problem three: the table is just large and you are nervous

Nervousness is not a technical trigger. If queries are fast and you have no purge need, large is fine. Postgres runs tables far bigger than yours in production every day. Add monitoring so you see trouble coming, and spend the engineering time elsewhere.

## The cost nobody mentions: migrating an existing table

Here is the part that turns a "quick win" into a quarter. Converting a live, already-huge table to partitions is the hard version of the job, because moving rows into partitions hits the same slow path as bulk deletes. Rough field numbers: a migration at 50 million rows is about a week of careful work with backfills and a cutover; at a billion rows it is a multi-month project. Partitioning a table before it is enormous is cheap. Doing it after is a migration with downtime risk.

That asymmetry is the actual decision. If you can see a retention need coming and the table is still modest, set up partitioning now while it is a day of work. If the table is already enormous and you have no purge requirement, the migration may cost more than the problem it solves.

## Archiving on its own

Archiving - copying old rows somewhere cheaper and deleting them from the hot table - can be enough without any partitioning, especially if your analytical questions live elsewhere. But archiving by deleting in batches is operationally awkward: you run it on a schedule, it fights with month-end reports, and depending on where you move the data you may not be able to query it easily later. If your old data mostly feeds reporting, the cleaner answer is often to send it to a [data warehouse](/post-do-you-need-a-data-warehouse-yet) and keep the operational table lean, rather than hand-rolling an archive job.

## How I decide in the room

Three questions. Is the table actually slow, or just big. Do you have a real retention or purge requirement. Is the table still small enough to convert cheaply. Slow: fix the index and the query first. Real purge need and still-modest size: partition by time now. Enormous already with no purge need: leave it, add monitoring, and revisit only if a retention requirement appears. The worst outcome is a team that spends a month partitioning a table whose only problem was a missing index.

## FAQ

### At what row count should I partition a Postgres table?

There is no magic number. Row count alone does not justify partitioning. Partition when you need cheap removal of old data by time, or when a well-indexed single table can no longer meet your query latency and you have confirmed indexing is not the fix.

### Will partitioning make my queries faster?

Only when the planner can prune partitions, which needs your query to filter on the partition key. Time-range queries benefit most. Queries on other columns, or scans across the whole range, see little or no gain and can even run slightly slower.

### Is archiving old rows enough on its own?

Sometimes. If you can tolerate a scheduled batch delete and your historical data mostly feeds reporting, archiving plus good indexing can carry you. The catch is that batch deletes are awkward to operate and can interfere with period-end reports.

### Should I move to NoSQL instead?

Usually not for this. If the pressure is table size and retention, Postgres partitioning handles it. The [NoSQL question](/post-do-you-need-nosql-yet) is about data shape and access patterns, not raw row count, and switching databases to avoid a partitioning task is a much larger bet.

If you are staring at a huge table and a loud group chat and cannot tell whether you have an index problem or a retention problem, that is a good half-hour conversation before anyone writes a migration. [Book a call](/book-a-call).
