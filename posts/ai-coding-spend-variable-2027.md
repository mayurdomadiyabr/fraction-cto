---
title: Why your 2027 AI coding spend will not sit still
slug: ai-coding-spend-variable-2027
date: '2026-12-25T06:22:03.338Z'
category: Pricing the work
excerpt: >-
  Budgeting AI coding tools as a flat per-seat line will be wrong by spring. The
  spend tracks work, not headcount. Model a range with a ceiling instead.
description: >-
  Why AI coding tool spend is a variable cost, where the monthly spikes come
  from, and how to budget it with a range and a cap for 2027.
author: The founder of Fraction
readTime: 6
draft: false
---

If you are putting AI coding tools into your 2027 budget as a flat per-seat line, the number will be wrong by spring. Seat licenses bill a fixed fee per engineer. The agentic tools your team actually reached for this year bill by usage, so the cost tracks how hard the tools work, not how many people you employ. Budget it as a range with a ceiling, not a single figure, or the line will embarrass you in a board meeting.

I set engineering budgets with founders every December, and this is the line that has changed the most in a single year. Two Decembers ago, "developer tools" was a small, predictable row: a few seat licenses, a CI plan, some monitoring. This year the same row has a usage-based component that can swing by a factor of five between a quiet month and a heavy one, and most founders are still modeling it like a magazine subscription.

## Why the old per-seat model breaks

A seat license is simple to budget because it is decoupled from work. You pay the same whether the engineer ships ten pull requests or one, whether they are on holiday or heads-down on a launch. Ten engineers times a fixed monthly fee is a number you can type into a spreadsheet and forget.

Agentic coding tools broke that decoupling on purpose. When an engineer hands an agent a task, the cost is driven by how much the agent reads, reasons, and writes to finish it: the size of the codebase it loads into context, the number of steps it takes, the times it retries. A small, well-scoped task is cheap. A sprawling refactor across a large repository, run by an agent that reloads context on every step, is not. The bill now moves with the shape of the work.

That is a feature, not a billing trick. Usage pricing is why a two-person team can afford capabilities that used to need a platform team. But it means the cost is a variable, and variables do not belong in a budget as a single flat number.

## Where the spikes actually come from

Three patterns produce the months that blow past the estimate.

The first is the heavy-refactor week. A migration, a framework upgrade, or a big cleanup is exactly the kind of work teams now hand to agents, and it is also the kind of work that touches the whole codebase. One such week can cost more in agent usage than the three quiet weeks around it combined. Nothing is broken; the spend simply followed the effort.

The second is the runaway loop. An agent pointed at an ambiguous task, or one without a clear stopping condition, can burn a surprising amount of usage retrying and second-guessing itself. This is the same failure mode as [an agent with no circuit breaker](/post-ai-agent-no-circuit-breaker), and here it shows up as a line on an invoice rather than an outage. A single misconfigured workflow left running can account for a startling share of a month's bill.

The third is quiet adoption. Your team finds the tools genuinely useful, so they use them more, and more of the team starts using them. That is good news for output and a steadily rising line nobody decided to approve. The spend grew because the habit grew, and nobody was watching the slope.

## How to budget a variable line

Model a range, not a point. For each usage-based tool, estimate a floor for a quiet month and a ceiling for a heavy one, and put both in the plan. The floor keeps you honest about the baseline; the ceiling is what you actually need to be able to absorb without a scramble. A plan that can only survive the floor is not a plan.

Set an alert well below the ceiling. Every one of these tools exposes usage data and most support spend alerts or caps. Wire an alert at a threshold that gives you a week of runway to react, not a notification that arrives after the damage. The point is not to block work; it is to make sure a runaway loop or a quiet creep is something you learn about on day two, not on the invoice.

Separate the baseline from the burst. Treat the predictable floor as a normal recurring cost and treat the headroom above it as a contingency you have consciously funded. This is the same discipline that belongs in [any serious engineering budget](/post-engineering-budget-2027), where the costs founders miss are almost always the variable ones they modeled as fixed.

Attribute the spend to work, not to seats. Once a quarter, look at what the usage actually bought. A heavy month tied to a migration that shipped is money well spent. A heavy month with nothing to show for it is the signal to look at how tasks are being scoped and whether anything is looping. The question is never "why is this tool expensive," it is "what did this spend produce," which is the same question you should ask of [a review bottleneck when agents write faster than anyone can check their work](/post-ai-review-bottleneck).

## What this means for the 2027 plan

The headline is not that AI coding is expensive. For most small teams it remains one of the highest-return lines in the budget, because it buys senior-level throughput that would otherwise cost far more in salary. The headline is that it is a variable cost wearing the costume of a fixed one, and the budgeting error is treating it as a seat count.

Teams are getting smaller while this line is growing, which makes the modeling matter more, not less. When your whole engineering function is three people and a set of agents, a usage line that swings by thousands of dollars is a material part of your burn, and a surprise there moves your runway. Plan the range, fund the ceiling, watch the slope, and tie the spend back to what shipped. Do that and the line becomes one of the easiest in the budget to defend. Ignore it and it becomes the line you apologize for. If you want a second set of experienced eyes on the 2027 engineering plan before it goes to the board, that is exactly the kind of review [one call](/book-a-call) is for.

## FAQ

### How much should a startup budget for AI coding tools per engineer?
There is no single correct per-engineer figure, because the cost is driven by usage rather than headcount. The better approach is to estimate a monthly floor and ceiling for your actual workload, fund the ceiling as headroom, and check current vendor pricing directly, since it changes often. A number copied from a blog will be stale and probably wrong for your codebase.

### Why did our AI coding bill jump even though we did not add anyone?
Because the bill tracks work, not people. A heavy refactor, a migration, broader adoption across the team, or a single agent stuck in a retry loop can all raise the cost with no change in headcount. Pull the usage breakdown for the spike month and tie it to what the team was doing; the cause is almost always visible there.

### Should we switch to tools with flat pricing to make budgeting easier?
Predictability has value, but do not trade away capability for it. Flat-priced tools are easier to budget and often less capable on the hardest tasks. A cleaner answer is to keep the usage-based tool and add a cap and alerts, so you get the capability with a ceiling you control rather than a weaker tool with a tidy invoice.

### How do I stop a runaway agent from running up the bill?
Set spend alerts and hard caps where the tool allows them, give agents clear stopping conditions, and avoid pointing them at vague, open-ended tasks. Review usage weekly during heavy build periods rather than monthly. The goal is to catch a misbehaving workflow within a day or two, not to discover it when the statement arrives.
