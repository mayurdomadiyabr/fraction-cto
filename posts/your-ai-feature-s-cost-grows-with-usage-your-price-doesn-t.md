---
title: Your AI feature's cost grows with usage. Your price doesn't
slug: your-ai-feature-s-cost-grows-with-usage-your-price-doesn-t
date: '2026-12-11T05:07:48.728Z'
category: Decisions
excerpt: >-
  Every AI call costs you money, and your heaviest users cost the most while
  often paying the same flat fee. Here is how to price before the bill teaches
  you.
description: >-
  AI inference costs scale with usage, not revenue. How early-stage founders
  should price an AI feature before power users turn it into a loss.
author: The founder of Fraction
readTime: 6
draft: false
---

Here is the decision, up front. If your product makes AI calls on every use, your cost grows with usage while a flat subscription does not, so your heaviest users can cost more than they pay. Before you scale, decide how you will keep that from inverting: a usage ceiling inside the plan, a usage-based or metered price, or a deliberate choice to absorb the cost as a loss leader. Pick one on purpose now, because the alternative is discovering it from a cloud bill that grew faster than your revenue.

This is the quiet trap under most early AI products in 2026. The demo is cheap because you are the only user. The pricing page says 29 dollars a month because that is what software costs. And then a few power users start hammering the feature, each call bills you for tokens, and the math that worked at ten users quietly breaks at a thousand.

## Why AI features break the usual SaaS math

Traditional software has near-zero marginal cost. Once it is built, the thousandth user costs almost the same to serve as the tenth, which is why flat monthly pricing works - your cost per user falls as you grow. An AI feature does not behave that way. Every generation, every chat turn, every document the model reads is a metered call to a provider, priced per token. Your cost per user does not fall with scale; it tracks how hard each user leans on the feature.

That changes the shape of the business. In classic SaaS, a power user is your best customer - high engagement, likely to renew, cheap to serve. In an AI product on flat pricing, a power user can be your worst customer, because engagement is the thing that costs you money. The person who runs the feature forty times a day on a 29-dollar plan may be costing you more than they pay, while the light user subsidizes them. You will not see it in a demo. You will see it when usage concentrates.

### The number that actually matters

The figure to compute is cost per active user per month, not cost per call. Take a real cohort, look at how many calls your heaviest decile makes, multiply by your per-call token cost at current model prices, and compare it to what that decile pays. If the top users cost more than their plan, you do not have a pricing problem you can grow out of - you have one that gets worse with every signup. Model prices have fallen over time, which tempts founders to assume the problem solves itself. It does not, because usage per user tends to rise as the feature gets more useful, and new, more capable models often cost more, not less.

## Your three real options

There are only three honest ways to handle a cost that scales with usage, and most products need a blend.

### Put a ceiling inside the plan

The simplest fix: keep flat pricing but cap what the plan includes. A number of generations, messages, or credits per month, with the limit set so a normal user never notices it and only the outliers hit it. This preserves the clean 29-dollar story while protecting you from the user who would otherwise run the feature into the ground. The art is setting the cap high enough that it feels generous and low enough that it bounds your worst case. Watch your real usage distribution before you pick the number; a cap chosen from a guess either annoys normal users or fails to catch the heavy ones.

### Charge for usage directly

Meter it. Charge per generation, per seat plus overage, or in credits the user buys. This aligns your price with your cost, so a power user paying more is a feature, not a wound. The cost is friction and predictability: buyers dislike bills they cannot forecast, and usage-based pricing is harder to put on a pricing page a founder can explain in one line. It works best when the value per use is high and obvious, so the customer is happy to pay more for using it more.

### Absorb it on purpose

Sometimes eating the cost is the right call - early on, to drive adoption, or when the AI feature sells a product that makes money elsewhere. That is a legitimate strategy, but only when it is a decision rather than an accident. Absorbing cost as a loss leader means you know the number, you have a date or a milestone at which it changes, and you are not mistaking a subsidy for a sustainable price. The danger is drifting into it unaware and calling a structural loss a growth phase.

## Fix the cost side too, not just the price

Pricing is half the lever. The other half is making each call cheaper, and the two decisions inform each other. Before you commit to a model and a price, know your cheaper-inference options: caching repeated requests so you do not pay twice for the same answer, using a smaller or cheaper model for the easy cases and reserving the expensive one for the hard ones, and, once the bill is real, the question of whether to [switch to an open-weight model](/post-switch-to-open-weight-model) or keep paying a provider. The build-versus-buy version of that is the same cost math as [self-hosting versus paying for managed](/post-self-host-or-managed): cheaper per call, but you own the operational burden.

There is also a product lever. Often the fix is not a bigger model but a tighter prompt or retrieval step, which is the choice behind [fine-tuning, RAG, or just a better prompt](/post-fine-tune-rag-or-better-prompt). A cheaper, narrower call that still answers the question beats an expensive, general one you are quietly subsidizing. Lowering the cost per call widens every pricing option you have.

## How I decide it with founders

When a founder shows me an AI feature headed for launch, the first thing I do is not look at the model. I look at the usage distribution and compute cost per active user for the heaviest decile against what they pay. If the top users are underwater, we pick a structure before launch - almost always a generous in-plan cap now, with a metered tier for the genuine heavy users, and a written decision about what we are willing to absorb and until when. Then we work the cost side in parallel so the cap can be generous. The whole point is to make the call deliberately, on paper, before the cloud bill makes it for you. If you want that math run against your own numbers, that is exactly what a [teardown](/teardown) is for.

## FAQ

### Why doesn't flat monthly pricing work for AI features?

Because flat pricing assumes near-zero marginal cost per user, which is true for traditional software but not for AI. Every AI call bills you per token, so your cost grows with how much each user uses the feature. On a flat plan, a heavy user can cost more than they pay while light users subsidize them.

### How do I know if I have this problem?

Compute cost per active user per month for your heaviest decile, not cost per call. Take real usage, multiply by your per-call token cost at current prices, and compare it to what those users pay. If your top users cost more than their plan, the problem gets worse with every signup rather than better with scale.

### Should I just use a cheaper model to fix it?

A cheaper model, caching, and tighter prompts all help, and you should pursue them. But cost reduction alone rarely fixes a structural mismatch between usage-based cost and flat revenue. Decide the pricing structure - an in-plan cap, metered pricing, or a deliberate subsidy - alongside the cost work, not instead of it.

### Is it ever fine to lose money on an AI feature?

Yes, when it is a decision, not an accident. A loss leader that drives adoption or sells a profitable product elsewhere can be sound, provided you know the number, have a milestone at which it changes, and are not mistaking a structural loss for a growth phase. The failure is drifting into the loss without noticing.
