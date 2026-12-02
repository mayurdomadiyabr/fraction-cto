---
title: GPT-5 and o3 shut off December 11. A nine-day plan
slug: openai-gpt-5-o3-shutdown-december
date: '2026-12-02T03:03:10.809Z'
category: Vendors
excerpt: >-
  OpenAI shuts down GPT-5, GPT-5 mini, nano, pro, o3 and o3-pro on December 11.
  How to find every call and switch safely in nine days.
description: >-
  OpenAI retires GPT-5, o3 and their snapshots on Dec 11, 2026. A nine-day plan
  to find calls, test replacements, switch safely and get alerted next time.
author: The founder of Fraction
readTime: 7
draft: false
---

On December 11, 2026, OpenAI shuts down GPT-5, GPT-5 mini, GPT-5 nano, GPT-5 pro, o3 and o3-pro in its API. The dated snapshot names go too, so pinning `gpt-5-2025-08-07` does not save you. All of this is listed on OpenAI's [deprecations page](https://developers.openai.com/api/docs/deprecations), which gave notice on June 11.

The short answer: if any feature in your product calls one of these models, you have nine days. That is enough to switch safely if you skip the nice-to-haves. Find every call today, test the replacement on real inputs this week, switch behind a setting you can flip back, and then add an automatic check so the next shutdown never surprises you.

## What is shutting down, and the stated replacement

From OpenAI's table, paraphrased:

| Model (and its dated snapshot) | Shutdown | Replacement OpenAI lists |
|---|---|---|
| `gpt-5` | Dec 11, 2026 | `gpt-6.2-sol` |
| `gpt-5-mini` | Dec 11, 2026 | `gpt-6.1-terra` |
| `gpt-5-nano` | Dec 11, 2026 | `gpt-6-luna` |
| `gpt-5-pro` | Dec 11, 2026 | `gpt-6.2-sol` with pro reasoning mode, in the Responses API |
| `o3` | Dec 11, 2026 | `gpt-6.2-sol` |
| `o3-pro` | Dec 11, 2026 | `gpt-6.2-sol` with pro reasoning mode, in the Responses API |

Two nearby dates matter if you use OpenAI heavily. Self-serve fine-tuning job creation ends on December 15, which we covered in [fine-tune, RAG, or a better prompt](/post-fine-tune-rag-or-better-prompt). GPT-4o and GPT-4.1 follow on January 14, covered in [OpenAI's January model shutdown](/post-openai-gpt-4o-api-shutdown-january). The same page says fine-tuned versions of the listed models follow their base model's shutdown schedule.

## Why founders are finding out now

Six months of notice should be plenty. In practice, these are the reasons a team learns about it in December.

### The email went to the wrong inbox

OpenAI says it emails customers who are actively using a deprecated model. That email goes to whoever owns the account. If that was a contractor, an agency or an engineer who has left, nobody read it. We see this pattern constantly with vendor notices of every kind.

### The model name lives in config, not code

Many teams moved the model name into an environment variable or a settings table so they could change it without a deploy. Good practice, but a code search for "gpt-5" finds nothing, and everyone assumes they are clear.

### A vendor calls it on your behalf

Some tools you pay for call OpenAI with your key, or with theirs. If a support widget, a writing assistant inside your app, or an internal automation was set up to use o3, it fails on the 11th, and the fix is on someone else's roadmap.

## A nine-day plan

This is the compressed version. If you have more time, give each step more room.

### Days 1 to 2: find every call

- Search the code and every config source, including environment variables in each environment, feature-flag values and database settings, for each model name in the table.
- Check OpenAI's usage dashboard for traffic by model over the last 30 days. Traffic you cannot explain is a call you have not found yet.
- List every third-party tool that holds an OpenAI key. Ask each vendor in writing which model it uses and when it moves.

Write the results in one list: feature, model, where the name is set, owner.

### Days 3 to 5: test the replacement on real inputs

Pull 20 to 50 real inputs per feature from logs, including the awkward ones. Run them through the current model and the replacement, side by side. Look at four things:

- Does the output still fit what your code expects, such as JSON fields, length and format?
- Is quality as good on the cases your customers care about?
- How does speed change at your normal traffic?
- How does cost per request change? Check OpenAI's pricing page for the replacement rather than assuming.

If you already keep an eval set, this is a day of work. If you do not, these 20 to 50 cases become one. We explain how to build it in [how to test an AI feature](/post-ai-feature-evals).

### Days 6 to 7: switch with a way back

Change the model name behind a setting you can flip without a deploy. Move a slice of traffic first if you can, watch errors and user complaints, then move the rest. Keep a written note of which prompt changes the new model needed.

### Days 8 to 9: buffer

Something will surprise you. A prompt that relied on a quirk of the old model, a timeout that is now too short, a vendor that has not moved. Leave these days empty for it. Do not plan to switch on December 11.

## The pro and reasoning features need extra care

If you used `gpt-5-pro` or `o3-pro`, read the replacement column carefully. OpenAI points to `gpt-6.2-sol` with a pro reasoning mode in the Responses API. If your code calls these models through an older endpoint, the change is not only a model name. Budget for an API change too, and test it first.

Reasoning-heavy features also tend to be the slow, expensive ones. That makes them the right place to ask whether every call really needs the top model, or whether some steps can run on a smaller one.

## Stop this from happening again

The real fix is not this migration. It is making the next one boring.

### Add an automatic shutdown check

OpenAI's page says the List models endpoint, `GET /v1/models`, returns an optional `shutdown_date` field for each model. A small scheduled job can compare every model your product uses against that field and alert your team channel when any date falls within 90 days. That is an afternoon of work, and it replaces depending on one email reaching the right person.

### Keep one list of AI dependencies

Every model, every vendor-hosted feature, every third-party tool that calls a model, with an owner. We argued for this in [the AI model your product runs on will be retired](/post-ai-model-deprecation-risk). The list is what turns a surprise into a calendar entry.

### Keep a fallback ready

A second model, even from another provider, tested on your eval set, gives you options when a shutdown, outage or price change lands. We covered the trade-offs in [what to do when your AI provider goes down](/post-ai-provider-outage-fallback).

## A short example

This is an illustrative composite, not one client.

A seed-stage startup had three AI features: ticket summaries on `gpt-5-mini`, a research assistant on `o3`, and a contract checker on `gpt-5-pro`. The founder learned about the shutdown from a newsletter. A code search turned up only the summaries, because the other two model names were set in a settings table an agency had built.

Day one found all three. The summaries moved in a day with no prompt changes. The research assistant needed two prompt edits after side-by-side tests showed longer answers. The contract checker needed the endpoint change and took most of the week. They switched on day seven and spent the buffer on the shutdown-date alert. The cost of the whole scramble was one engineer for a week, which the alert should save next time.

## When to bring in help

If your list from days one and two is long, or nobody on the team owns the AI features any more, this is a good moment for an outside look. A [technical teardown](/teardown) maps every AI dependency and its dates in one pass. Our [pricing](/pricing) page shows how that is scoped, or you can [book a call](/book-a-call) and bring your list.

## FAQ

### Will calls to GPT-5 or o3 automatically move to the new model?

Do not count on it. The deprecations page defines shutdown as the model no longer accepting requests through the standard API. Plan for failed requests and switch the model name yourself.

### Does pinning a dated snapshot like gpt-5-2025-08-07 keep it running?

No. The dated snapshots are listed with the same December 11 shutdown date.

### Can we keep using a fine-tuned model built on one of these?

OpenAI says fine-tuned versions follow the same shutdown schedule as their base models. Plan to move that feature as well.

### Is there any way to keep the old model after December 11?

The page says some developers may be able to provision dedicated capacity for continued access after shutdown. Treat that as a conversation with OpenAI sales, not a plan for an early-stage startup.

### How do we avoid this next time?

Run a scheduled check against the `shutdown_date` field from the List models endpoint, keep one owned list of AI dependencies, and keep an eval set so any switch takes days, not weeks.
