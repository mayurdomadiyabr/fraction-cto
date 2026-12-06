---
title: Prisma Accelerate retired on December 1. Is your app still using it?
slug: prisma-accelerate-retired-december-1
date: '2026-12-06T06:29:21.600Z'
category: Vendors
excerpt: >-
  Standalone Prisma Accelerate retired on December 1, 2026. What changed, who is
  affected, and the one-week plan to move off it without a connection outage.
description: >-
  Prisma retired standalone Accelerate on Dec 1, 2026. Who is affected, why the
  lost query cache matters most, and a one-week plan to move off it.
author: The founder of Fraction
readTime: 8
draft: false
---

Prisma retired standalone Accelerate on December 1, 2026. If your app uses Prisma ORM and its database connection string starts with `prisma://`, check today which kind of Accelerate you are on. If Accelerate sits in front of your own database, Prisma's docs say it is retired, and you need to connect directly or through another pooler. If you are on Prisma's own hosted Postgres, you have more time: those connections keep working, with at least 30 days' notice before any new cutoff.

The connection string is the easy part. What catches teams out is the query cache. Accelerate cached query results at the edge, and Prisma says plainly that there is no drop-in replacement. Every query that relied on the cache will hit your database once you move. That is the part worth planning.

## What Accelerate did, and what was retired

Accelerate did two jobs, as [Prisma's own Accelerate overview](https://www.prisma.io/docs/accelerate) describes them. It pooled database connections, which matters on serverless and edge platforms where every function instance can open its own connections and exhaust the database. And it cached query results, through a `cacheStrategy` option you could add to any query with a time-to-live.

The retirement applies to Accelerate in front of a database you run yourself, PostgreSQL or not. Prisma's October changelog first said the December 1 date also covered hosted Prisma Postgres connections that route through Accelerate. A November update to [that changelog entry](https://www.prisma.io/changelog/2026-10-02) changed course: hosted Prisma Postgres connections, the ones using `prisma+postgres://accelerate.prisma-data.net` URLs, keep working past December 1, with at least 30 days' notice before a new cutoff. December 1 still applies to everyone else.

So the three situations are:

- Accelerate in front of your own database (Neon, Supabase, RDS, a self-hosted server, MySQL, MongoDB). Retired on December 1. Act now.
- Prisma Postgres reached through an Accelerate URL. Still working, but on borrowed time with a 30-day notice window. Plan the move this quarter.
- Prisma ORM 8 projects. Prisma says ORM 8 does not use hosted Accelerate, so there is nothing to switch.

If you are not sure which one you are, that is the first finding. It usually means nobody on the team currently owns the database layer.

## Why the cache is the real risk

Swapping a connection string takes an afternoon. Losing a cache you forgot you had can take down production.

Here is the pattern I would look for. Early on, someone added `cacheStrategy: { ttl: 60 }` to the queries behind the busiest pages: the product catalogue, the public profile, the dashboard summary. It made those pages fast and kept database load low. Nobody thought about it again, because it worked.

Remove Accelerate and those queries go straight to the database on every request. Prisma's [guide to removing Accelerate while keeping your database](https://www.prisma.io/docs/accelerate/keep-your-database) spells it out: queries that used `cacheStrategy` now run against your database, so account for the extra load and latency before switching production traffic. Prisma also says query caching is not on its immediate roadmap for Prisma Postgres.

A page that was served from cache 59 times out of 60 now makes 60 database calls. On a small database with a modest connection limit, that is how a quiet migration becomes an incident. It is the same shape of risk I described in [what an hour of downtime costs you](/post-cost-of-an-hour-of-downtime): the cost lands on the day you least expect it.

## A one-week plan to move off Accelerate

This is the plan I would run with a startup team of two to five engineers. It assumes Accelerate in front of your own database; if you are on hosted Prisma Postgres, the same steps apply, just without the deadline pressure.

### Day 1: find every place Accelerate is used

Search the codebase and build configuration for the strings Prisma lists in its guide: `@prisma/extension-accelerate`, `withAccelerate`, `accelerateUrl`, `cacheStrategy`, `withAccelerateInfo`, `$accelerate`, `prisma://`, `--no-engine`, `--accelerate` and `--data-proxy`. Check every environment's `DATABASE_URL`, not only production: preview deployments, staging, background workers, cron jobs and any scripts that run outside the main app.

Prisma's guide notes that the caching APIs are not silently ignored once the extension is removed. TypeScript will flag them, but plain JavaScript and untyped code can fail at runtime instead. Search for them explicitly.

### Day 2: decide how the app will connect

The right replacement depends on where your code runs.

- A long-running Node.js or Bun server can often connect directly, if the database's connection limit covers your workload and you reuse one Prisma Client across requests.
- Serverless functions need pooling, because each instance can open its own pool. Use your database host's pooled connection string, or put a pooler in front of the database.
- Edge runtimes need a driver that can connect without a TCP socket. If yours cannot, move database access to a regular runtime.

Keep two URLs if you use a pooler: the pooled one for application queries, and a direct one for migrations and admin commands. Prisma calls this out because the URL that works for Prisma Migrate is not always the right runtime URL.

### Day 3: list every cached query and size the load

For each `cacheStrategy` you found, write down the page or endpoint it serves, its traffic, and its TTL. Multiply out what the database will see without the cache. For most queries the answer is "fine". For the two or three busiest, decide what replaces the cache: a database index, an application-level cache you already run, caching at the HTTP layer, or simply accepting the load if the database has headroom.

This is the step teams skip, and it is the one that matters.

### Day 4: change staging and load-test it

Swap the connection, remove the extension and the caching calls, and deploy to staging. Then send it realistic concurrency while watching database connections, timeouts, errors and query latency. Prisma's guide lists the same checks. A short load test is enough; my notes on [whether you need a load test](/post-load-test-before-launch) cover how small it can be.

### Day 5: move production, then clean up

Switch production during a quiet window, with the old configuration ready to roll back if your situation allows it. Watch connection counts and latency for the next 24 hours. When it is stable, remove the Accelerate URL and API keys from your settings and secret stores, so nobody points a new service at it by mistake.

## Should you move to Prisma Postgres instead?

Prisma recommends it. Their docs pitch Prisma Postgres as one service that pools connections on every plan and runs the database, priced on operations and storage rather than compute hours.

My view: do not combine two migrations under deadline pressure. If Accelerate sat in front of a database you are happy with, the cheapest safe move is to keep that database and connect through its own pooler. Moving your data to a new host is a separate decision with its own risks, and deserves its own evaluation, as in [self-host or pay for managed](/post-self-host-or-managed). Make it next quarter, deliberately, not this week because a vendor nudged you.

If you are already on hosted Prisma Postgres through an Accelerate URL, switching to its pooled connection keeps your data where it is. That is a small change, and worth doing before the 30-day notice arrives rather than after.

## What this says about your stack

Accelerate is a useful example of a pattern that keeps repeating. A managed service quietly did two jobs. Retiring it is announced as a connection change, and the second job, the cache, is the one that hurts. The [CircleCI API shutdown](/post-circleci-legacy-api-shutdown-2027) and most AI model retirements follow the same shape: the headline is easy, the dependency underneath is not.

Two habits make these cheaper. Keep a short list of every managed service in the request path and what each one actually does for you. And wrap vendor-specific features behind your own code where it is cheap to do so, as I argue in [the case for a thin vendor abstraction layer](/post-vendor-abstraction-layer). A cache you call through your own helper is a one-file change. A cache option sprinkled across forty queries is a week.

## A worked example

An illustrative composite: a seed-stage B2B app runs on serverless functions with Postgres on a managed host, with Accelerate in front for pooling. Eighteen months ago a contractor added a 60-second cache to the queries behind the customer dashboard, which every user loads on login.

The team swaps the connection string on December 2 and deploys. Logins slow down within the hour, then time out at the morning peak, because the dashboard queries now hit the database on every page load and the connection limit is reached. Rolling back is not an option. They add an index and a short application-level cache by the afternoon. The fix was small. Finding the cause took most of the day, because nobody remembered the cache existed.

The same team, running the Day 3 step first, would have found those dashboard queries in ten minutes.

## Frequently asked questions

### Is Prisma Accelerate completely shut down?

Standalone Accelerate, in front of your own database, retired on December 1, 2026. Hosted connections to Prisma Postgres through Accelerate URLs keep working for now, and Prisma has promised at least 30 days' notice before a new cutoff.

### Is there a replacement for Accelerate's query cache?

Not a drop-in one. Prisma says Prisma Postgres has no query cache and caching is not on its immediate roadmap. You need an index, an application cache or HTTP caching, or enough database headroom to absorb the load.

### Do I have to move my database to Prisma Postgres?

No. Prisma recommends it, but you can keep your database and connect directly or through your host's pooler. I would keep the two decisions separate.

### How do I know if my app uses Accelerate?

Check whether any environment's database URL starts with `prisma://` or `prisma+postgres://accelerate`, and search the code for `withAccelerate` and `cacheStrategy`. If you want a second pair of eyes on the stack, a [technical teardown](/teardown) covers dependencies like this one, [pricing](/pricing) is published, or you can [book a call](/book-a-call).
