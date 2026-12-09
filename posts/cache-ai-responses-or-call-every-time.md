---
title: Your AI feature calls the model every time. Should you cache it?
slug: cache-ai-responses-or-call-every-time
date: '2026-12-09T03:27:14.102Z'
category: Decisions
excerpt: >-
  The bill scales with the usage you want more of, and the latency is the
  model's, not yours. Three kinds of caching fix different parts of that.
description: >-
  Your AI feature hits the model on every request. When prompt caching, semantic
  caching, or precomputing is actually worth the effort.
author: The founder of Fraction
readTime: 5
draft: false
---

Your AI feature works. Then the invoice arrives, and it scales almost linearly with how much people use the thing you want them to use more. Every request is a full model call: you pay for the input tokens, you pay for the output tokens, and the user waits for generation each time. The instinct is to cache. Good instinct, wrong result if you do not know which cache solves your problem.

Short answer. If many requests share a long, identical prefix (a big system prompt, a fixed document), turn on provider prompt caching - it is close to free to adopt and cuts the prefill cost. If users ask the same or similar questions repeatedly, add an application-level response cache so a hit skips the model entirely. If the output is predictable and the input set is small, precompute it and do not call the model live at all. Before any of it, measure your hit rate, because a cache with a low hit rate is just more code to maintain.

## Three caches, three different savings

The word "cache" hides three mechanisms that save different money. Mixing them up is why teams add caching and watch the bill barely move.

### Prompt caching, at the provider

Prompt caching reuses the model's computation on a repeated input prefix. It operates at the model layer and does not bypass the model: you still generate a fresh response and still pay for output tokens. What it removes is the redundant prefill work on the shared prefix. On some providers a cache read is priced around a tenth of the normal input cost, roughly a 90 percent discount on that portion. The default lifetime is short, a few minutes, with longer windows available at extra cost.

This is the cheapest win to adopt, because it often needs little more than a flag or a cache marker, and it helps most when you send a large fixed context with every call. It does nothing for your output-token bill.

### Semantic caching, in your application

Semantic caching stores past answers and returns one when a new question is close enough to an old one, skipping the model entirely on a hit. That saves both input and output tokens, so the savings per hit are much larger than prompt caching gives. It fits when users ask similar things in different words: support questions, common lookups, FAQ-style prompts.

The cost is correctness. A semantic cache can return a stale or subtly wrong answer if your similarity threshold is loose or the underlying data changed. You own that risk. Scope the cache per user or per data version where answers are not universal, and set freshness rules deliberately. This is close in spirit to [adding a cache versus fixing the query](/post-your-app-is-slow-add-a-cache-or-fix-the-query): a cache is a promise that the old answer is still right.

### Precomputing, so there is no live call

If the set of inputs is small and known, do not cache a live call, avoid the live call. Generate the outputs in a batch job ahead of time, store them, and serve them. Summaries of a fixed catalog, tags for existing records, canned responses for known states: these do not need to hit the model when the user shows up. A [job queue or scheduled batch](/post-do-you-need-a-job-queue-yet) does the work off the request path, and the user gets an instant, free answer.

## Measure the hit rate before you believe any number

The "cut your LLM costs 90 percent" headlines are marketing-grade until you measure. The only number that matters is your hit rate on your traffic. A semantic cache that hits 10 percent of the time saves roughly 10 percent, minus the cost and complexity of running it. Log a week of real requests, measure how often a cache would have hit, and only then project savings. I have watched teams build a semantic cache for traffic that was almost entirely unique questions, and save nothing for the effort.

This is the same discipline as [rate limiting your AI endpoint](/post-api-rate-limiting-yet): you instrument first, then decide, because intuition about your own traffic is usually wrong.

## How I decide in the room

I go in order of effort. First, is there a big fixed prefix - if so, turn on prompt caching today, it is nearly free. Second, can I precompute - if the inputs are known and bounded, batch them and skip live calls. Third, do users repeat themselves - if the logs say yes, build a scoped response cache with explicit freshness rules. If none of those is true, caching is not your lever: a smaller or cheaper model, a shorter prompt, or fewer calls will move the bill more than a cache that never hits.

The mistake is reaching for the hardest cache first. Semantic caching is the most work and the most correctness risk, and teams often build it before trying the flag that costs an afternoon.

## FAQ

### What is the difference between prompt caching and semantic caching?

Prompt caching reuses model computation on a shared input prefix but still generates a fresh answer, so it cuts prefill cost only. Semantic caching returns a stored answer when a new query is similar enough, skipping the model and saving both input and output tokens. Prompt caching helps with novel queries that share a long prefix; semantic caching helps when people ask the same thing in different words.

### Will caching reduce latency as well as cost?

Semantic caching and precomputing cut latency sharply on a hit, because you skip generation entirely. Prompt caching mainly cuts cost and gives a smaller latency gain, since the model still generates the output.

### Is a cache hit ever the wrong answer?

Yes, and that is the real risk. A response cache can serve a stale or inappropriate answer if the data changed or the match was too loose. Scope caches to the right user and data version, set freshness rules, and do not cache anything where a slightly wrong answer causes harm.

### We have very few repeated queries. Should we still cache?

Probably not a response cache. If your traffic is mostly unique, prompt caching on a shared prefix may still help, but a semantic cache will barely hit. Put the effort into a cheaper model or a tighter prompt instead.

If your AI bill is climbing and you cannot tell whether the fix is a cache, a cheaper model, or fewer calls, that is a quick call worth having before you build anything. [Book a call](/book-a-call), or see how we [price the work](/pricing).
