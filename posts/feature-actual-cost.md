---
title: What did your last feature actually cost? Count it first
slug: feature-actual-cost
date: '2026-11-29T06:39:53.259Z'
category: Pricing the work
excerpt: >-
  Most founders know payroll but not what a finished feature cost. A one-hour
  method to count it, including the parts nobody likes to count.
description: >-
  Work out what a finished feature really cost: loaded salary, share of each
  week, the 60-day tail, and run costs. A worked example and FAQ.
author: The founder of Fraction
readTime: 6
draft: false
---

Most founders can tell you what they pay their engineering team each month. Very few can tell you what the last feature cost. That gap matters, because every roadmap argument is really a pricing argument: is this feature worth what it will cost us? If you have never priced a finished feature, you have nothing to check your next estimate against.

The good news is that you do not need time tracking or a finance team to get a usable number. You need four inputs, about an hour, and the honesty to include the parts nobody likes to count.

## Why the number is almost always higher than you think

When a founder guesses what a feature cost, they usually multiply the engineer's salary by the weeks it took. That misses three things.

First, salary is not the cost of an employee. In the United States, the Bureau of Labor Statistics [Employer Costs for Employee Compensation](https://www.bls.gov/ecec/) series has shown for years that wages are only about 70 percent of what private employers spend on compensation; benefits, payroll taxes, and insurance make up roughly the other 30 percent. A $160,000 engineer costs closer to $210,000 a year before you buy them a laptop or a single software seat.

Second, nobody spends a full week on one feature. Meetings, code review for others, bug fixes, on-call, and the occasional fire take a real share of every week. In the teams I work with, a focused feature gets somewhere between 50 and 70 percent of an engineer's week. That is a rule of thumb, not a benchmark, but it is closer to reality than 100 percent.

Third, features do not end at launch. The bug fixes in the first month, the support questions, the dashboard someone added, and the one customer who needed it to work slightly differently all belong to the feature. So does everyone else who touched it: design, product, QA, and you.

## The four inputs

Here is the method I use with founders. It takes an hour with your calendar, your issue tracker, and your payroll export.

### 1. Loaded cost per person per week

Take annual salary, add about 30 percent for benefits and taxes if you are a US employer (use your actual payroll numbers if you have them), add tools and equipment, and divide by about 46 working weeks. For contractors, use the invoiced rate, because the contractor has already priced their overheads in.

### 2. Calendar weeks each person was involved

Use the issue tracker or the pull request history, not memory. Find the first ticket and the last merged change, including the fixes after launch. Memory consistently shortens projects; git history does not.

### 3. Share of each week spent on it

Ask each person, privately, roughly what share of those weeks went to this feature. Accept ranges. "Most of it" becomes 70 percent; "maybe a day a week" becomes 20 percent.

### 4. The tail

Add the first 60 days after launch: bug fixes, support time, and any new infrastructure the feature needs every month. Infrastructure and third-party fees are recurring, so record them separately as a monthly number.

## A worked example

This is an illustrative composite, not a single client. A seed-stage B2B company built a customer-facing reporting module. The founder's guess was "about three weeks of one engineer, so maybe $10,000."

| Person | Loaded weekly cost | Weeks involved | Share | Cost |
|---|---|---|---|---|
| Senior engineer | $4,600 | 7 | 70% | $22,540 |
| Second engineer | $3,700 | 4 | 40% | $5,920 |
| Designer (contract) | $2,500 | 2 | 50% | $2,500 |
| Founder as product owner | $3,000 | 7 | 15% | $3,150 |
| Post-launch fixes and support | | | | $3,800 |
| **Total one-off** | | | | **$37,910** |

On top of that, the module needed a read replica and a reporting library licence: about $420 a month, or roughly $5,000 a year, for as long as the feature exists.

The feature took seven weeks, not three, and cost almost four times the guess. Nothing went wrong. That is what a normal feature costs once you count it properly.

## What to do with the number

A cost on its own is trivia. It becomes useful when you compare it with something.

**Compare it with what the feature earns.** If the reporting module was built to close two deals worth $24,000 a year each, the one-off cost pays back in under a year, and the monthly run cost is small next to the revenue. If it was built because one prospect asked and then did not sign, the same $38,000 looks very different. This is the same logic I use for [measuring whether a fractional CTO is worth the money](/post-fractional-cto-roi): count what changed, not what was spent.

**Compare it with your next estimate.** If your team estimated three weeks and took seven, the next "three-week" feature is probably also seven. You do not need to punish anyone for that. You need to plan with a multiplier until the estimates improve.

**Compare it with the run cost.** A feature that costs $40,000 once and $5,000 a year forever is a different decision from one that costs $40,000 and nothing after. Features with ongoing costs are the ones worth revisiting yearly, and some of them become [the feature you should kill, not maintain](/post-kill-the-feature).

## Mistakes that make the number useless

- **Counting only engineers.** Product, design, QA, and founder time are real. Leaving them out makes cheap-looking features that are not cheap.
- **Stopping at launch.** The first 60 days after release often add 10 to 20 percent to the one-off cost. Leave it out and every feature looks cheaper than it was.
- **Treating it as a performance review.** The moment people believe the number will be used against them, the shares they report shrink. Make it clear this is about planning, not blame.
- **Doing it once.** One feature tells you a story. Three or four tell you a pattern, and the pattern is what lets you price the next roadmap honestly.

## When this is worth doing

You do not need to cost every ticket. Do it for any feature that took more than two calendar weeks, any feature built for a specific customer or deal, and anything you are about to build a second version of. For a team of three to eight engineers, that is usually a handful of features a quarter.

If you are about to fund a roadmap and want someone to sanity-check what it will really cost before you commit, that is the kind of thing we look at in a [technical teardown](/teardown). If you would rather talk it through first, [book a call](/book-a-call).

## FAQ

### Do I need time tracking to cost a feature?

No. Issue tracker dates, pull request history, and a private ten-minute conversation with each person give you a number within about 20 percent. That is accurate enough to make decisions with. Time tracking adds precision you rarely need and costs trust you usually do.

### What overhead should I add to salary?

If you are a US employer, BLS data puts benefits at roughly 30 percent of total compensation cost, so salary times 1.3 to 1.4 is a sensible starting point. Use your own payroll and benefits numbers when you have them, and adjust for your country, because employer costs vary a lot by jurisdiction.

### Should I include my own time as founder?

Yes. Price it at what you would pay someone to do the same product work. Founder time is the scarcest resource in an early company, and leaving it out hides the real cost of features that need you in every meeting.

### How do I cost a feature built by an agency?

Start with the invoices, then add your own team's time managing the agency, reviewing work, and fixing what came back. The agency invoice is often 70 to 80 percent of the true cost, not all of it.
