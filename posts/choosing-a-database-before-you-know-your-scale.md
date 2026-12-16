---
title: Choosing a database before you know your scale
slug: choosing-a-database-before-you-know-your-scale
date: '2026-12-16T04:00:48.738Z'
category: Decisions
excerpt: >-
  Most teams debate SQL versus NoSQL for a product with forty users. The honest
  question is simpler: do you have a real reason not to start on Postgres?
description: >-
  Why most startups should default to Postgres, the real exceptions, and how to
  decide your first database in an afternoon.
author: The founder of Fraction
readTime: 5
draft: false
---

Most early teams spend a week debating SQL versus NoSQL for a product that has forty users. It is the wrong debate. The real decision is narrower and more honest: do you have a specific reason not to start on Postgres? Usually you do not, and the week is better spent shipping.

I have sat in this conversation a dozen times with founders from pre-seed to Series A. The pattern is always the same. Someone read that their favorite unicorn runs a sharded document store, so the plan is to build like a company a thousand times their size. Then six months in they are fighting their own infrastructure instead of their market.

## Start with Postgres unless you can name the reason not to

Postgres is boring, and boring is the point. One managed instance on RDS, Cloud SQL, Neon, or Supabase will carry you through tens of thousands of users and well past the point most startups fail for reasons that have nothing to do with the database.

It also quietly covers the features founders think they need a separate system for:

- Structured relational data, obviously, with real transactions and foreign keys.
- Semi-structured data through jsonb columns, so you can store flexible blobs without giving up queries.
- Full-text search good enough for a product's first search box.
- Geospatial queries through the PostGIS extension.
- Vector similarity for AI features through the pgvector extension.

So the question "do we need a document database for flexible data" usually answers itself: jsonb gives you flexibility inside a database you already understand. The question "do we need a vector database for embeddings" usually answers itself too, until you are storing many millions of vectors.

When a founder tells me they are choosing a document store because their data is unstructured, I ask them to describe three queries they will run against it. Within two minutes we are describing tables and joins. The data was relational. It usually is.

## Name the exceptions out loud

There are real reasons to reach for something other than Postgres on day one. The discipline is to say the reason out loud and check that it is true today, not true in an imagined future.

Reach for a specialized store when:

- You are ingesting high-volume time-series or event data, such as metrics, logs, or clickstream, where a purpose-built engine earns its keep. Even then, many teams start with Postgres and a sane retention policy.
- You genuinely need a global, low-latency key-value layer at the edge, and you have measured that latency matters to the product.
- You have a search experience that is core to the product, not a side feature. That is a build-versus-buy decision in its own right.

Notice what is not on that list: "we might get big", "it felt more modern", "the last place I worked used it". Those are not reasons. They are vibes, and vibes do not survive a 2am incident when nobody on the team has operated the thing before.

## The cost is operational, not just technical

The hidden bill on an exotic database is not the hosting line item. It is the hours. Every system you run is something your small team has to back up, monitor, upgrade, and debug under pressure. A second database doubles that surface area for a feature that a column in your first database could have served.

This is the same logic as adding a [read replica before you have measured a need for one](/post-database-read-replica-yet): the right time is when a real problem demands it, not when it feels grown-up. Picking a database is a reversible-enough decision early and an expensive one late, so spend your irreversibility budget carefully.

If you want a simple rule: one Postgres, one cache if and when a query is actually slow, and a specialized store only when you can point at the number that forced your hand.

## How I decide it in a session

When I do this with a team, the whole thing takes an afternoon:

1. List the top ten queries the product will run in the next three months.
2. Check whether Postgres serves all ten acceptably. It almost always does.
3. Identify any single workload that is genuinely a bad fit and size it honestly: how much data, how fast, how soon.
4. If and only if one survives that sizing, pick one specialized tool for that one workload, and keep Postgres as the system of record.

That is it. The goal is not the cleverest architecture. It is the fewest moving parts that answer your real queries, so your engineers spend their time on the product and not on plumbing. The same instinct shows up when choosing [an ORM or raw SQL](/post-orm-or-raw-sql): pick the boring default, and reach for complexity only when a measured need appears.

## FAQ

### Is Postgres really enough for a Series A startup?
For the overwhelming majority, yes. Most products at that stage serve thousands to low tens of thousands of users, which a single well-configured instance handles comfortably. Companies that outgrow it usually do so on one specific workload, not the whole database.

### What about MySQL?
MySQL is a fine choice and the reasoning here applies to it equally. The point is not Postgres specifically; it is picking one mature, well-understood relational database and resisting the urge to add more systems before a measured need appears.

### When should we actually add a second database?
When you can state the workload, its size today, and the specific limit in your primary database it is hitting. If you cannot fill in all three, you are not ready, and adding it will cost you more in operations than it saves.

### Should AI features change the decision?
Not at the start. pgvector lets you store and query embeddings inside Postgres, which is plenty until you are at many millions of vectors or need specialized indexing. Start there and move only when you measure a ceiling.

If you are weighing a database or any other early architecture call and want a second opinion from someone who has run these systems in production, [book a call](/book-a-call) or send it in for a [teardown](/teardown).
