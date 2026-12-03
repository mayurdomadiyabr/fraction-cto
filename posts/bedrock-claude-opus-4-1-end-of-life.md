---
title: Claude Opus 4.1 leaves Bedrock on January 8. Check your other models
slug: bedrock-claude-opus-4-1-end-of-life
date: '2026-12-03T02:47:26.172Z'
category: Vendors
excerpt: >-
  Claude Opus 4.1 stops working on Amazon Bedrock on January 8, 2027. Why
  Bedrock dates differ from Anthropic's, the 15-day trap, and a 7-step plan.
description: >-
  Claude Opus 4.1 reaches end of life on Amazon Bedrock on Jan 8, 2027.
  Bedrock's own dates, the 15-day inactivity trap, and a seven-step plan.
author: The founder of Fraction
readTime: 6
draft: false
---

If your product calls Claude Opus 4.1 through Amazon Bedrock, it stops working on January 8, 2027. After that date, AWS says requests fail with a `ResourceNotFoundException`, and nothing switches you to a newer model automatically. The bigger lesson is that Bedrock runs its own retirement schedule, separate from the model provider's. Several other models now have Bedrock dates in the first half of 2027, and a quiet 15-day rule can cut you off before the official date.

This post is for founders and small teams who use Bedrock for AI features, even if only as a backup path. It covers what changes, why the dates catch people out, and a short plan to get ahead of it.

## What AWS has announced

The [Claude Opus 4.1 model card on Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-4-1.html) lists the model as Legacy in all Regions, with an end-of-life date of January 8, 2027. The [Bedrock model lifecycle page for older models](https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html) adds the timeline for model ID `anthropic.claude-opus-4-1-20250805-v1:0` in us-east-1, us-east-2 and us-west-2:

- **Legacy from July 8, 2026.**
- **Public extended access from October 8, 2026.** During this part of the Legacy period, AWS says active users can keep going until end of life but should expect higher pricing, set by the provider.
- **End of life on January 8, 2027.**

The same page lists other Anthropic models further along the path. Claude Sonnet 4.5 entered Legacy on October 8, 2026 in most commercial Regions, with public extended access from January 8, 2027 and end of life on April 8, 2027. Claude Opus 4.5 entered Legacy on November 23, 2026, with extended access from February 23, 2027 and end of life on May 23, 2027. Other providers have dates on the same page, many of them in March 2027.

## Why this catches small teams out

Most founders track model retirements from the provider's own announcements. That is not enough on Bedrock. AWS is explicit on its lifecycle page: Bedrock dates are specific to Bedrock and may differ from dates the provider publishes, and for Bedrock usage only the Bedrock dates apply. If you read Anthropic's deprecation page and assume it covers your Bedrock calls, you may be working from the wrong calendar.

Three other rules from the AWS pages matter more than the headline date.

**The 15-day inactivity rule.** Once a model is Legacy, AWS says new customers cannot use it, and existing customers may lose access after 15 days of inactivity. This is the trap. A model you call only from a fallback path, a weekly batch job, or a staging environment can go quiet for two weeks and lose access well before January 8. You find out when the fallback fires during an incident, which is exactly when you need it.

**Regional differences.** AWS notes that lifecycle state can differ by Region. A table that lists three Regions does not mean the model stays forever in the others. If you run in more than one Region, check each one.

**Higher prices before the end.** Public extended access is a price signal, not a grace period. If you are still on Opus 4.1 today, you may already be paying more for it than you were in the summer.

## A seven-step plan before January 8

This is the plan we use with teams that have AI features built on Bedrock. Most small teams can finish it in a few working days.

### 1. Find every Bedrock model ID you call

Search the codebase, config files, infrastructure code and environment variables for `anthropic.`, `us.anthropic.` and other provider prefixes. Include Lambda functions, scheduled jobs, notebooks and anything an agency built for you. Write the results in one list with the model ID, the Region, and the feature that depends on it.

Here is an illustrative composite. A seed-stage team believed it used one model. The search found three: the main model in the product, an older model in a nightly summary job, and Opus 4.1 in a fallback that only ran when the primary call timed out. The fallback had not fired in weeks.

### 2. Check the live lifecycle state, not a blog post

Call `ListFoundationModels` or `GetFoundationModel` in each Region you use and read the `modelLifecycle` field. That is the source AWS points to. Add this check to a scheduled job so it alerts you when any model you depend on moves to Legacy.

### 3. Test the replacement on your own cases

Pick an Active model and run it against a fixed set of real inputs from your product. Compare quality, latency and cost per request. A newer model is often better, but prompts tuned for one model can behave differently on another. If you do not have a test set, now is the time to build one. Our guide to [evals for AI features](/post-ai-feature-evals) shows how small that set can start.

### 4. Switch in config, not in code

Move the model ID into configuration if it is hard-coded. Then switch one feature at a time, starting with the least risky. Keep the old ID available to roll back until you are confident, but only until early January.

### 5. Fix the fallback path

If your fallback points at a Legacy model, it may already be dead under the 15-day rule. Point it at an Active model and test it on purpose by forcing a primary failure in staging. A fallback you never exercise is a fallback you cannot trust. We cover the design side in [what to do when your AI provider goes down](/post-ai-provider-outage-fallback).

### 6. Check fine-tuned and provisioned models

AWS says you cannot create new Provisioned Throughput for a Legacy model, and for models under the newer lifecycle policy you cannot start new fine-tuning jobs on one either. If you have a custom model on Opus 4.1, plan to rebuild it on a newer base model and allow time for that work.

### 7. Write down the dates

Put every model's end-of-life date, from the Bedrock pages, into the same calendar you use for certificate renewals and contract dates. Name an owner. This is boring, and it is the step that prevents next year's scramble.

## What this means beyond one model

Every AI feature now has a shelf life measured in months, not years. That changes how you should build:

- **Treat model IDs as dependencies with expiry dates.** Track them like you track libraries with known end-of-support dates. Our post on [AI model deprecation risk](/post-ai-model-deprecation-risk) goes deeper on managing that risk.
- **Keep a thin layer between your product and the model.** One place to change a model name beats twenty. We discuss when that is worth it in [whether you need a vendor abstraction layer](/post-vendor-abstraction-layer).
- **Budget for a migration every few months.** Small, routine switches are cheap. A forced switch under a deadline is not.

If you also call OpenAI directly, the same pattern applies there: see [the GPT-4o API shutdown in January](/post-openai-gpt-4o-api-shutdown-january).

## When to bring in help

If your list from step one is longer than you expected, or nobody on the team owns the AI features any more, an outside review can save time. A [technical teardown](/teardown) maps every AI and cloud dependency with its dates in one pass. Our [pricing](/pricing) page shows how that is scoped, or you can [book a call](/book-a-call) and bring your list.

## FAQ

### Will Bedrock move my Opus 4.1 calls to a newer model automatically?

No. AWS says migration does not happen automatically. You need to change the model ID in your application before January 8, 2027.

### Does Anthropic's deprecation schedule apply to Bedrock?

Not directly. AWS states that Bedrock lifecycle dates may differ from the provider's, and only the Bedrock dates apply to Bedrock usage. Check the Bedrock model card or lifecycle page for each model you call.

### Can I lose access before the end-of-life date?

Yes. AWS says existing customers may lose access to a Legacy model after 15 days of inactivity. Rarely used paths, such as fallbacks and staging, are most at risk.

### Why did our Opus 4.1 costs go up?

Opus 4.1 entered public extended access on October 8, 2026 in its listed Regions. AWS says to expect higher pricing during this period, set by the provider.

### How do we know which models will retire next?

Call `ListFoundationModels` in each Region you use and check the `modelLifecycle` field on a schedule. Alert when anything you depend on changes state, and read the Bedrock lifecycle page when it does.
