---
title: 'What an hour of downtime costs you, before you buy uptime'
slug: cost-of-an-hour-of-downtime
date: '2026-11-29T06:39:53.798Z'
category: Pricing the work
excerpt: >-
  Industry downtime numbers do not fit a startup. Work out your own from lost
  revenue, churn risk, SLA credits and team time.
description: >-
  Calculate what an hour of downtime costs your startup, then use it to decide
  how much reliability, on-call and redundancy to pay for.
author: The founder of Fraction
readTime: 6
draft: false
---

Every reliability proposal eventually reaches the same question: is this worth the money? A second region, a better on-call setup, a paid monitoring tool, a month of the team fixing flaky infrastructure instead of shipping. You cannot answer that without knowing what an hour of downtime costs you, and most founders have never worked it out.

The short answer: an hour of downtime costs you the revenue you cannot collect, the customers it pushes toward leaving, the contract credits you owe, and the team time spent on the incident and the clean-up. For most early B2B companies, the first number is small and the second one is what matters. Work out your own figure in an afternoon, then use it to decide how much reliability to buy.

## Why industry numbers do not help

You will find large per-minute downtime figures quoted all over the internet. They are usually old, usually based on large enterprises, and often from vendors selling uptime. A seed-stage SaaS company with 60 customers does not lose thousands of dollars a minute, and pretending it does leads to over-buying reliability you cannot afford.

Your number is specific to your product, your customers, and your contracts. That is good news: it means you can calculate it.

## The four parts of the cost

### 1. Lost revenue during the outage

If customers pay a subscription, an hour of downtime usually costs you nothing directly; they paid for the month already. If you take a cut of transactions, process orders, or charge per use, you lose the revenue that would have flowed in that hour. Some of it comes back later when people retry, some of it does not.

To estimate: take revenue per hour in your busiest period, and multiply by the share you believe does not come back. For a marketplace, that might be 30 to 50 percent. For a subscription tool, it might be close to zero. These are rules of thumb; check your own data after the next incident.

### 2. Churn risk

This is the big one for most B2B companies. One outage rarely loses a customer. A pattern of them, especially during a customer's busy period, does. Estimate it like this: how many customers would seriously consider leaving after an outage of this length at a bad time, times their annual contract value, times a probability you are honest about.

### 3. Contract credits

If your contracts include an uptime SLA, an outage can trigger service credits. Read your actual contracts. Many early companies have signed enterprise paper with 99.9 percent commitments without noticing that 99.9 percent allows only about 43 minutes of downtime a month. The [Google SRE availability table](https://sre.google/sre-book/availability-table/) is a useful reference for what each level of nines allows.

### 4. Team time

An incident pulls in engineers, a founder, and often customer success, then there is the post-incident review and the follow-up work. Price that at loaded cost. It is often bigger than people expect, because an hour of outage can easily mean a day of disrupted work across the team.

## A worked example

This is an illustrative composite. A Series A B2B platform has 120 customers, an average contract of $30,000 a year, and an SLA promising 99.9 percent monthly uptime with a 10 percent credit for a breach. It has a two-hour outage on a weekday afternoon.

| Part | Estimate | Cost |
|---|---|---|
| Lost revenue | Subscription only, none lost directly | $0 |
| SLA credits | 8 enterprise customers on the SLA, monthly fee $2,500, 10% credit | $2,000 |
| Churn risk | 3 customers at risk, 15% chance each leaves, $30,000 each | $13,500 |
| Team time | 5 people, one day each, $900 loaded per day | $4,500 |
| **Total** | | **about $20,000** |

So an outage of that length, at that time, costs this company something like $10,000 an hour. If they average one such incident a quarter, that is roughly $80,000 a year of expected cost. That is the budget ceiling for reliability work aimed at preventing it, not the floor.

## Using the number to decide what to buy

Now the reliability conversation becomes a pricing conversation.

**If a fix costs much less than the expected annual downtime cost, do it.** Better alerting, a runbook, and a proper on-call rota often cost a few thousand dollars and cut incident length in half. That is an easy decision. The detail on when to pay for this kind of tooling is in [when to pay for observability](/post-flying-blind-in-prod-when-to-pay-for-observability).

**If a fix costs more than the expected cost, wait or find a cheaper fix.** A multi-region active-active setup can cost more each year in engineering and cloud spend than the outages it prevents at an early stage. It may be right later. It is often wrong now.

**Spend on duration before frequency.** For most early companies, the cheapest wins come from detecting outages faster and recovering faster, not from preventing every possible failure. A two-hour outage that becomes a twenty-minute outage cuts most of the cost.

**Use an error budget to stop arguing.** Google's SRE practice of agreeing a target and an [error budget policy](https://sre.google/workbook/error-budget-policy/) turns "should we stop and fix reliability" from an opinion into a rule. When you have burned the budget, reliability work comes first. If that tension sounds familiar, see [freeze features and fix reliability, or keep shipping](/post-feature-freeze-reliability).

## Mistakes to avoid

- **Using a single average.** An hour at 3am on a Sunday and an hour during a customer's month-end close are different numbers. Price your worst realistic hour, not your average one.
- **Ignoring the SLA you signed.** Sales teams sign uptime promises the infrastructure cannot meet. Find out before a customer does.
- **Buying reliability to feel safe.** Spending more than the expected cost of downtime is insurance you cannot afford. Spend to the number.
- **Never recalculating.** The number changes every time you sign a large customer or change pricing. Revisit it each quarter.

## What to do this week

Pull your contracts and list every uptime commitment. List your ten largest customers and mark which ones would be seriously upset by a two-hour outage at their busiest time. Work out the four parts above. You will end up with a dollar figure per hour, and every reliability proposal after that can be judged against it.

If you want someone to pressure-test the number and the reliability plan behind it, that is a regular part of a [technical teardown](/teardown). Or [book a call](/book-a-call) and we can work through it together.

## FAQ

### How much does an hour of downtime cost a startup?

It depends almost entirely on your business model and contracts. A subscription product with no SLA may lose very little directly; a transaction business or one with enterprise SLAs can lose a lot. Calculate your own number from lost revenue, churn risk, contract credits, and team time rather than using an industry average.

### What uptime should an early-stage SaaS promise?

Promise what your setup can actually deliver, measured over a month, with credits you can afford. Many early companies are better off committing to 99.5 percent, which allows about three and a half hours a month, than to 99.9 percent, which allows about 43 minutes.

### Should I put downtime cost in front of my board?

Yes, as a single annual expected-cost number with the reliability spend next to it. It turns a technical topic into a budget decision the board can follow.

### Is it worth buying a status page?

A status page does not prevent downtime, but it can cut support load and churn risk during an incident because customers see that you know. For an early company, a simple one is usually enough; see [do you need a status page yet](/post-do-you-need-a-status-page-yet).
