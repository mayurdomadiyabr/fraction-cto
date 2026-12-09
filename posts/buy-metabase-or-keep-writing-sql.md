---
title: 'Your team keeps asking you for numbers. Buy Metabase, or keep SQL?'
slug: buy-metabase-or-keep-writing-sql
date: '2026-12-09T03:27:14.330Z'
category: Decisions
excerpt: >-
  You have quietly become the company query engine. The fix is not always a BI
  tool, and it is never pointed at your production database.
description: >-
  Your team keeps asking you to pull numbers. When a BI tool like Metabase pays
  off, and when a read replica plus SQL is enough.
author: The founder of Fraction
readTime: 5
draft: false
---

Every few days someone pings you. How many signups last week. What is revenue by plan. Which accounts churned. You write the query, paste the result, move on. Individually each takes five minutes. Together they have quietly made you the company's reporting layer, and the queue never empties. At some point you wonder whether to buy a BI tool. Good question. The answer has two parts, and the second one matters more than the tool you pick.

Short answer. If a few non-technical people need to answer their own recurring questions, a self-serve BI tool like Metabase earns its place, and the open-source edition is free to self-host. But point it at a read replica, never your production database. If it is mostly you and one other technical person asking occasional questions, a replica plus saved SQL queries is cheaper and probably enough. The decision is about how many non-technical people need self-serve, not about whether SQL is beneath you.

## The question under the question

"Should we buy a BI tool" is really two questions stacked together.

The first is who needs the answers. If the people asking can read a dashboard but cannot write SQL, and they ask recurring questions, a tool pays off because it removes you from the loop. If the askers are technical, or the questions are genuinely one-off investigations, a tool adds a layer without removing much work.

The second, quieter question is where the queries run. Today you are probably querying production, because that is where the data is. That is the thing to fix first, tool or no tool. Analytical queries - big scans, group-bys over months of data - compete with the queries your customers depend on, and one heavy dashboard can slow the app for everyone. This is the same failure mode as [one customer's query slowing the whole app](/post-your-app-is-slow-add-a-cache-or-fix-the-query), except this time you caused it with a dashboard.

## Fix the database question first

Before you compare tools, stand up a read replica and point all reporting at it. A managed read replica runs roughly 50 to 300 dollars a month depending on size, and it buys you two things: reporting queries stop threatening production, and you have a safe place for a BI tool to connect to later. Even if you never buy a tool, the replica alone is usually worth it the first time a month-end report would otherwise have locked up checkout.

This is also where a lot of "we need a data warehouse" conversations actually belong. A replica handles internal reporting for a long time. A [data warehouse](/post-do-you-need-a-data-warehouse-yet) is for when you are combining many sources or running analytics a replica cannot keep up with, and it brings its own pipeline to build and maintain. Do not skip the cheap step to buy the expensive one.

## When the BI tool earns its keep

A self-serve BI tool is worth it when several non-technical people need to answer recurring questions without you. The open-source Metabase is free to self-host, which makes the entry cost low. The real costs show up as you grow: cloud plans charge a base fee plus a per-user rate, and everyone who signs in counts as a billable user, so the price tracks the number of viewers, not the number of dashboards. Moving up a tier for single sign-on or embedding can roughly double both the base and the per-seat rate. None of that is a reason to avoid it. It is a reason to count your expected viewers before you pick a plan.

The value is real: people stop waiting on you, questions get answered the moment they are asked, and the common ones become saved dashboards. The failure mode is buying the tool and pointing it at production anyway, or buying it for two technical users who were perfectly happy writing SQL.

## When SQL and a replica are enough

If the asking is mostly you and another engineer, keep writing SQL against the replica and save the queries you run often. You keep full control, you pay only for the replica, and you avoid a per-seat bill for a tool two people would use. Many teams run this way well past their first revenue, and the discipline of saved, named queries beats a sprawl of dashboards nobody trusts - which is its own [well-worn failure](/post-three-dashboards-three-numbers), where three tools show three different customer counts.

The signal to graduate is simple: when non-technical people start asking the same questions on a schedule, and you are the bottleneck, buy the tool. Until then you are paying for seats to solve a problem you do not have yet.

## How I decide in the room

Two questions decide it. Who is asking, technical or not. How often, recurring or one-off. Non-technical people asking recurring questions: get the replica, then add a self-serve tool. Technical people asking occasional questions: replica plus saved SQL. Either way the replica comes first, because querying production for reports is a problem you want to end regardless of which path you take. And if the honest answer is that you need a person, not a tool, that is the [first data hire question](/post-first-data-hire-yet), not a software purchase.

## FAQ

### Is self-hosted Metabase really free?

The open-source edition has no license fee, so self-hosting is free of software cost. You still pay for the server it runs on, a read replica to query, and your own time to maintain it. The license is the cheap part; the infrastructure and upkeep are the real bill.

### Why not just let the BI tool query production?

Because reporting queries are heavy and compete with customer traffic. A single large dashboard query can slow or lock parts of your app. Point any BI tool, and any reporting SQL, at a read replica so analytics never threatens the database your product runs on.

### When is a data warehouse the right step instead?

When you are joining several data sources, or your reporting outgrows what a replica can serve. A warehouse adds a data pipeline to build and run, so it is a bigger commitment. For most early teams a read replica handles internal reporting for a long time first.

### Does a BI tool replace knowing SQL?

No. Tools like Metabase let non-technical people click to build questions, but technical users still drop to SQL for anything complex, and performance can suffer on very large or heavily filtered queries. The tool widens who can ask; it does not remove SQL.

If you are the company's query engine and are not sure whether the fix is a replica, a tool, or a hire, that is exactly the kind of call we are built for. [Book a call](/book-a-call) and we will map it to your team size.
