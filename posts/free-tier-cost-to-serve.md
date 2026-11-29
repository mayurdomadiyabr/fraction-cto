---
title: Your free tier has a price. Work out what a free user costs
slug: free-tier-cost-to-serve
date: '2026-11-29T06:39:53.494Z'
category: Pricing the work
excerpt: >-
  Free users still use servers, vendor seats, support and engineering time. How
  to price one and check whether the free plan pays its way.
description: >-
  What does a free user cost a SaaS startup? Five cost lines, a break-even check
  against conversion, and fixes that keep growth intact.
author: The founder of Fraction
readTime: 6
draft: false
---

A free plan is a pricing decision, and it has a price. The users on it pay nothing, but they still use servers, storage, email, support, and engineering time. Most early founders never add those up, so the free tier grows quietly until someone notices that the cloud bill is rising faster than revenue.

The short answer: work out the marginal monthly cost of one active free user, multiply by how long free users stay, and compare that with how much revenue each free user brings in through conversion. If the second number is not comfortably bigger, change the free tier before it gets bigger.

## What a free user actually costs

There are five places the money goes. Only the first one shows up clearly on a bill.

### Infrastructure that scales with usage

Compute, database load, storage, bandwidth, and any per-call third-party API. For a simple CRUD app this can be pennies per user per month. For anything that stores files, processes media, sends messages, or calls an AI model, it can be dollars. The question to ask your engineers is not "what is our cloud bill" but "what does the bill go up by when one more active free user shows up."

### Per-user vendor fees

Email delivery, SMS, authentication, analytics, error tracking, and customer messaging tools often price by monthly active user or by event. These are easy to miss because they sit on different invoices. Add them up per active user.

### Support

Free users ask questions. If they share a support queue with paying customers, they also slow down the answers paying customers get. Even a rough estimate helps: tickets per hundred free users per month, times the minutes per ticket, times what an hour of support costs you.

### Abuse and fraud

Free tiers attract sign-up bots, spam, crypto miners, and people using your product to send things you do not want to be associated with. Fighting that costs engineering time and sometimes reputation, for example when your email domain gets flagged.

### Engineering attention

Every limit, quota, upgrade prompt, and "free plan only" bug is engineering work that does not ship paid features. This one is hard to measure, but if your team spends a day a week on free-tier issues, that is 20 percent of an engineer.

## The break-even check

Here is the arithmetic I use with founders. All numbers below are illustrative, not benchmarks.

1. **Marginal cost per active free user per month.** Say $0.60 for infrastructure and vendor fees, plus $0.25 for support. Call it $0.85.
2. **How long a free user stays active.** Say six months on average. That is about $5.10 per free user over their life.
3. **Revenue each free user brings through conversion.** If 3 percent of free users eventually pay, and a paying customer is worth $600 in gross profit over their life, each free user is worth about $18 in expected gross profit.

In this example the free tier earns $18 for every $5 it costs, and it is a healthy acquisition channel. Now change one input. If the product calls an AI model on every action and the marginal cost is $4 a month, the same free user costs $24 and is worth $18. Every new free sign-up now loses money, and growth makes it worse.

Published free-to-paid conversion figures vary widely between sources and product types, so do not borrow someone else's. Use your own conversion data, even if it is from three months of history. If you do not have the data yet, that is the first thing to fix.

## Signs your free tier costs more than it earns

- Cloud costs grow faster than paid revenue, month after month.
- A small share of free accounts uses most of your free-tier resources.
- Support time goes mostly to people who have never paid and probably never will.
- Your engineers have a list of "free plan problems" that never gets shorter.
- Investors ask about gross margin and the answer depends on whether you include free users. That question comes up in diligence; I cover it in [your gross margin is a technical question](/post-gross-margin-technical-question).

## How to fix it without killing growth

You rarely need to delete the free plan. The fixes usually live in the limits.

**Cap the expensive resource, not the useful feature.** If storage or AI calls drive the cost, cap those and leave the core product usable. Users rarely resent a clear limit; they resent a product that feels broken.

**Expire inactive accounts and their data.** Accounts that have not logged in for months still cost storage and backups. A clear retention policy, announced in advance, is fair to users and to your bill.

**Separate support.** Give free users documentation and community help, and keep human support for paying customers. Say so plainly in the plan description.

**Try a reverse trial.** Some products do better giving new users the full paid product for a limited time and then dropping them to a smaller free plan. It shows them what they are giving up.

**Rate-limit the endpoints that cost money.** If a single free user can trigger hundreds of expensive calls, that is a reliability problem as well as a cost problem. The engineering side of this is covered in [do you need rate limiting yet](/post-api-rate-limiting-yet).

## When to remove a free tier

Sometimes the right answer is to end it. PlanetScale, a database company, [retired its free Hobby plan in April 2024](https://planetscale.com/blog/planetscale-forever) as part of a broader push toward profitability. If your free users rarely convert, cost real money each, and are not bringing you referrals or word of mouth, a time-limited trial may serve you better. If you do remove it, give generous notice, offer a clear export path, and grandfather anyone who has been an advocate.

## What I would do this month

Ask an engineer to produce one number: marginal monthly cost per active free user, including vendor fees. Ask whoever handles support for the share of tickets from free accounts. Pull your conversion rate. Put the three into the break-even check above. It is a two-hour exercise and it usually settles a debate that has been running for months.

If the numbers say your free tier is a problem and you want help choosing limits that do not damage the product, that is a good use of a [short call](/book-a-call). For a broader look at cost-to-serve and architecture before you raise, see the [technical teardown](/teardown).

## FAQ

### How much should a free user cost per month?

There is no universal right number. What matters is the ratio: lifetime cost per free user should be well below the expected gross profit each free user brings through conversion. A free user costing $1 a month can be fine for a product with strong conversion and a disaster for one where nobody upgrades.

### Is a free trial cheaper than a free plan?

Usually, because the cost stops when the trial ends. A free plan costs money for as long as the user stays. Trials suit products whose value shows quickly; free plans suit products that spread by word of mouth or team invites.

### Should AI features be available on a free plan?

Only with a hard cap. AI calls are often the most expensive thing a user can do in your product, and the cost per call can change when your vendor changes prices. Give free users a small monthly allowance and make the limit visible.

### How do I count engineering time spent on the free tier?

Tag issues that exist only because of free users for one quarter. The count is usually higher than anyone expects, and it is the number that persuades a team to simplify the plan.
