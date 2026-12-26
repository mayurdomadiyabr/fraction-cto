---
title: 'Your AI inference bill is COGS, not R&D'
slug: ai-inference-bill-is-cogs
date: '2026-12-26T02:51:32.349Z'
category: Decisions
excerpt: >-
  The money you spend running a model in your product is cost of goods sold, not
  R and D. Filing it there hides a margin problem until the bill is big enough
  to hurt.
description: >-
  Inference is cost of goods sold, not R&D. Here is why that reclassification
  matters and how to budget it for 2027.
author: The founder of Fraction
readTime: 6
draft: false
---

Short answer: the money you spend on AI inference, meaning the per-call cost of running a model inside your product, is cost of goods sold, not research and development. It scales with usage, it recurs for every month a customer stays, and it comes straight out of gross margin. Filing it under R and D keeps it invisible until the bill is large enough to hurt. If inference sits in your product's critical path, move it to the COGS line and plan it there.

I have watched a lot of early-stage founders set their first real AI budget this quarter, heading into 2027. The single most common mistake is not spending too much. It is putting inference on the wrong line, so nobody notices the margin leaking out the bottom until a usage spike makes it obvious.

## Why founders file inference under the wrong line

When you first add a model to your product, inference feels like part of building. You are experimenting, swapping prompts, trying models. That work genuinely is R and D. The problem is that the experiment quietly becomes a dependency, and the spending keeps its old label.

### R and D is a choice; inference is a consequence

Research spend is discretionary. You can pause a model evaluation, slow a refactor, or cut a spike that is not paying off. Inference in a shipped feature is none of those things. Every time a customer uses the feature, you pay, whether or not you planned for it that month. That is the defining property of cost of goods sold: it is the cost you cannot avoid while still delivering the thing the customer pays for.

A simple test settles the question. If a new customer signs up tomorrow and uses the product normally, does your model spend go up? If yes, that spend is COGS. If the only way your inference bill grows is because your team is building or testing, it is still R and D. Most products that have shipped an AI feature fail this test in the direction of COGS and have not updated their books to match.

### The hidden margin problem

Gross margin is revenue minus the cost of delivering the product. Leave inference in R and D and your reported gross margin looks like a clean software business at eighty or ninety percent. Move inference where it belongs and the true number can be meaningfully lower, sometimes dramatically so for products that make heavy model calls per user action.

This matters because the people who fund you will do the reclassification themselves. Investors rebuilding your numbers in diligence will pull inference into COGS as a matter of course, and the gross margin they compute is the one they will underwrite. I wrote about that recalculation in [which AI customers lose you money, and how diligence finds them](/post-per-customer-ai-margin-diligence). If your internal books say ninety percent and theirs say sixty, the gap costs you more trust than the lower number ever would have.

## How to budget inference for 2027

The fix is not to spend less on AI. It is to see the run-time cost clearly, separate from the build-time cost, and plan each on its own terms.

### Separate build-time from run-time

Split your AI budget into two lines. Build-time is model evaluation, prompt engineering, fine-tuning experiments, and the tooling your engineers use to work faster. That stays in R and D and competes with your other engineering investments. Run-time is the inference your live product consumes to serve customers. That goes in COGS and competes with your other delivery costs.

Industry surveys give a rough sense of scale. In one late-2025 survey of engineering organizations, close to half were allocating one to three percent of their engineering budget to AI tooling, with a further quarter planning four percent or more. Separately, one widely cited estimate put a typical startup's AI spend at ten to fifteen percent of total R and D. Those numbers blur build-time and run-time together, which is exactly the habit to break. Your own split is the number that matters.

### Put a number on cost per active user

Once run-time is its own line, divide it by active users or by the unit your pricing is based on. Cost per active user, or cost per job, or cost per workspace. This single number is the most useful thing you can know about your AI product's economics, because it tells you whether growth makes your margin better or worse.

Healthy products see this number fall as they scale, through caching, cheaper models for easy calls, and prompt discipline. Unhealthy ones see it hold flat or rise, which means every new customer you win makes the margin problem bigger. If you only track total spend, you cannot tell which kind of product you have. I have sat with founders who were thrilled about a usage spike that was actually destroying their margin, because nobody was watching the per-user number.

### Decide what you will do when the model price moves

Inference is one of the few COGS lines a vendor can change without warning. A model price change, a rate-limit shift, or a forced migration to a newer and pricier model can move your gross margin overnight, and you do not control the timing. I covered that specific exposure in [your AI vendor can change its price and move your margin](/post-ai-vendor-repricing-margin). Budget a buffer for it, know which calls you could downgrade to a cheaper model under pressure, and do not price your product on a model cost you are assuming stays flat.

## What this changes about hiring and fundraising

Reclassifying inference ripples outward in two useful ways.

On fundraising, your gross margin becomes defensible. When you present a lower but honest margin and can explain the per-user trend and your levers to improve it, you look like a founder who understands their own cost structure. That is worth more than a flattering number that falls apart under one question.

On hiring, it reframes a decision founders get wrong. A founder staring at a rising inference bill often reaches for an engineer to optimize it. Sometimes that is right. Often the bigger lever is a pricing or packaging change, or a prompt and caching pass that takes days, not a hire. Seeing inference as COGS forces the question that headcount spending usually dodges: what is the cheapest way to protect this margin? That is the same discipline I argue for in [what senior engineering judgment is actually worth](/post-paying-for-judgment).

None of this requires new accounting software or a finance hire. It requires one decision: stop treating the cost of serving customers as the cost of inventing the product. Make that split before you set your 2027 numbers, and the margin problems that usually surprise founders in diligence become problems you saw coming.

## FAQ

### Is all AI spend cost of goods sold?
No. Spend that scales with customer usage is COGS. Spend on building, evaluating, and improving the product is R and D. The dividing line is whether a new customer using the product normally increases the cost. Most teams have both and should budget them as separate lines.

### How much of my budget should inference be?
There is no single right figure, because it depends on how model-heavy your product is. The useful target is not a percentage of budget but a falling cost per active user. If that number drops as you grow, your inference spend is healthy at almost any level. If it rises, you have a margin problem that more spending will not fix.

### Does calling inference COGS hurt my valuation?
It lowers your reported gross margin, but it does not hurt you with serious investors, because they recalculate it that way regardless. What hurts is presenting an inflated margin that collapses in diligence. An honest, lower margin you can explain and show a plan to improve beats a flattering one you cannot defend.

If you are setting your 2027 AI budget and are not sure which of your spend is COGS, what your cost per user is doing, or where the margin is leaking, that is a good thing to work through with an outside technical partner before the numbers are locked. [See how a fractional CTO engagement works](/pricing), or [book a call](/book-a-call) and we can pull your AI costs apart together.
