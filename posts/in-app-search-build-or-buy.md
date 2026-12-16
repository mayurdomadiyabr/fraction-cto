---
title: 'In-app search: build it, or buy it?'
slug: in-app-search-build-or-buy
date: '2026-12-16T04:00:49.258Z'
category: Decisions
excerpt: >-
  Every product grows a search box. The real decision is not which search engine
  to buy, but whether the database you already run can do the job yet.
description: >-
  When Postgres full-text search is enough, the limits that justify a hosted
  search service, and why not to self-host a search cluster early.
author: The founder of Fraction
readTime: 5
draft: false
---

Every product eventually grows a search box, and every search box eventually disappoints someone. The question founders ask me is "which search engine should we use". The better question is "do we need a search engine at all yet, or does the database we already run do the job".

Search is one of those features where the gap between "works in the demo" and "works for users" is enormous, and where it is easy to spend three weeks building the wrong thing.

## Start with the database you already have

If your search box exists to help someone find a record by name, email, title, or a few fields, your existing Postgres can almost certainly do it. Postgres full-text search handles stemming, ranking, and multi-column matching, and for a first search box it is more than enough.

The advantages are the same ones that make a boring stack a good stack:

- No new system to run, monitor, or keep in sync.
- Search results are always consistent with your data, because they are your data. There is no indexing pipeline to lag or fail.
- You can ship it in an afternoon and learn what people actually search for before you invest.

This is the same "do you need it yet" test I apply to [a job queue before the load justifies one](/post-do-you-need-a-job-queue-yet): the default answer is "not yet", and the burden of proof is on the thing that adds a moving part.

## Know the limits that justify buying

Postgres full-text search runs out of road in ways you can name in advance. Reach for a dedicated search product when you hit one of these, not before:

- You need typo tolerance and instant type-ahead that feels effortless. Users expect "teh" to find "the", and they expect results as they type. Database search is not built for that experience.
- Your corpus is large and the ranking needs to be genuinely good, with faceting, synonyms, and relevance tuning.
- Search is a core part of the product rather than a convenience, so the quality of results directly affects whether people stay.
- You need the same search across many data sources, not one table.

When you do cross that line, the honest choice for a small team is a hosted search service, not running your own cluster. Managed options such as Algolia, Typesense Cloud, and Meilisearch Cloud exist precisely so that a ten-person company does not have to become a search-infrastructure company.

## Do not self-host a search cluster early

The tempting middle path is to run your own open-source search engine on a server because the license is free. For most early teams this is a trap, and it is worth being blunt about why.

A search cluster is a stateful distributed system. Self-hosting it means you now own its memory tuning, its backups, its version upgrades, its failure modes, and the 2am page when it falls over. The software is free; the operations are not. I have watched a two-engineer team lose a week to a search server that ran out of memory and took down an unrelated part of the app with it.

Free software you operate yourself is only cheap if your engineers' time is worth nothing, and at a startup it is the most expensive thing you have. This is the same reasoning behind a [build-versus-buy decision on an AI feature](/post-build-or-buy-ai-agent): the question is never just the license fee, it is the total cost of ownership including the hours.

## A decision path that holds up

Put plainly, here is the order I walk teams through:

1. Can Postgres full-text search serve the search box you need in the next three months? If yes, ship that and move on.
2. If not, is the reason a specific, nameable limit, such as typo tolerance, scale, relevance, or cross-source search? Write it down.
3. If you have a named limit, pick a hosted search service and integrate it. Keep your database as the source of truth and treat the search index as a derived, rebuildable copy.
4. Only consider self-hosting if search becomes so central and so large that the economics genuinely flip, and you have hired someone who has operated it before.

Most products never get past step one for a long time, and that is a feature, not a failure. The best search box is the one your users can find things in, built with the fewest systems you can get away with.

## FAQ

### Is Postgres full-text search good enough for production?
For a first search box over your own records, yes. It gives you ranking, stemming, and multi-field matching without a new system. It struggles with instant type-ahead and heavy typo tolerance, which is the signal to move to a dedicated service.

### Should we use a vector database for search instead?
Only if you specifically need semantic or AI-powered search, and even then pgvector inside Postgres covers you until you are at a large scale. Most search needs are keyword lookups, and reaching for embeddings first over-complicates a simple problem.

### Algolia is expensive. Is that the only option?
No. Typesense and Meilisearch offer managed clouds that are often cheaper, and the gap in features has narrowed. The decision that matters is hosted versus self-hosted, not which specific vendor; pick a managed option and spend your energy on relevance, not servers.

### How do we keep the search index in sync with the database?
Treat the index as a derived copy and update it when the underlying record changes, with a periodic full rebuild as a safety net. Never make the search index your source of truth; if it drifts or is lost, you want to be able to rebuild it from the database.

If you are staring at a search box and not sure whether to reach for Postgres or a vendor, send the use case in for a [teardown](/teardown) or [book a call](/book-a-call).
