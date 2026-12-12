---
title: Which AI customers lose you money? Diligence will find them
slug: per-customer-ai-margin-diligence
date: '2026-12-12T02:46:38.985Z'
category: Fundraising
excerpt: >-
  Your blended gross margin can look healthy while your heaviest users cost more
  than they pay. Diligence breaks the number down by customer, so you should
  first.
description: >-
  Diligence breaks AI gross margin down per customer. Why your heaviest users
  may be unprofitable, and what to measure before investors do.
author: The founder of Fraction
readTime: 4
draft: false
---

A founder told me their AI product ran at a 68 percent gross margin, which is a fine number to raise on. Then a reviewer asked for margin by customer, and the picture changed. Their top ten accounts, the logos on the deck, were running at a loss because they used the product the most. The blended number was healthy. The distribution was not.

This is the trap of usage-based cost against fixed-price revenue, and diligence is now good at finding it.

## Why the blended number hides the problem

When you charge a flat monthly price but your inference cost rises with how much a customer uses the product, your margin varies by customer. A light user is wildly profitable. A heavy user can cost more than they pay. Average those together and you get a number that looks fine and tells you almost nothing about the risk underneath.

The specific danger is that your best customers, by engagement, are often your worst by margin. The accounts you are proudest of, the ones you put on the deck, may be the ones quietly losing you money. If growth means more heavy users, revenue can climb while margin falls. That is not a company getting stronger. It is a company getting more expensive to run.

Reviewers know this pattern and they ask for the breakdown on purpose. A healthy blended margin with a long tail of unprofitable heavy users is a different investment than a healthy margin that holds across the base, and they will not take the average on faith.

### What investors ask

- What is your gross margin per customer, not blended?
- Who are your most expensive customers to serve, and are they profitable?
- As a customer uses the product more, does margin improve or decay?
- What happens to margin if your highest-usage accounts double their usage?

The point of these questions is to find the shape of the curve, not the single number. The [gross margin question in diligence](/post-gross-margin-technical-question) is really this question in disguise, and the breakdown is the honest answer to it.

## What to measure before the raise

You need to attribute inference cost to each customer. That means logging usage per account and tying it to what that account pays. Once you can see cost and revenue side by side per customer, three things fall out: who is unprofitable, how margin moves with usage, and what your pricing has to do to fix it.

This is close cousin to a problem that catches teams on its own: [customers quietly using far more than they pay for](/post-unbilled-usage-before-raise). The same per-account instrumentation surfaces both. If you have never built it, that is the first task, because without it every margin answer you give is a guess.

### Having the fix ready matters more than having the problem solved

You do not have to walk into diligence with perfect unit economics. Early AI products often have margin problems, and reviewers know it. What changes the conversation is showing that you see the problem and have a credible plan: usage-based pricing on the heavy tier, a cost reduction on the expensive path, a cap, or a renegotiation at renewal.

A founder who says "our top three accounts are underwater, here is why, and here is the pricing change shipping next quarter" is in a far stronger position than one who presents a clean blended number and gets the breakdown pulled out of them. The first founder understands their business. The second is about to learn something uncomfortable in front of an investor.

## How we approach it

When we work a raise on a usage-heavy AI product, per-customer margin is one of the first things we instrument, because the blended number is almost always hiding something. Sometimes the fix is pricing, sometimes it is an architecture change on the expensive path, sometimes it is simply knowing which customers not to chase. The value is seeing the real shape before the reviewer does.

If your product bills a flat price but your costs scale with usage, and you have never looked at margin per customer, that is worth doing before your next raise. You can [book a call](/book-a-call) and we will help you find the customers that are costing you money and the plan to fix it.

## FAQ

### Is an unprofitable customer always a problem?
Not always. A flagship logo you serve at a loss can be worth it for the reference or the expansion path. The problem is not knowing it is unprofitable, or having a growing base of them with no plan. Deliberate is fine. Accidental is the risk.

### What margin do investors expect from an AI product?
It varies and the benchmarks are inconsistent, with sources putting AI-first software anywhere from the mid-range up toward traditional software levels at scale. The number that matters in the room is less the absolute figure and more whether margin improves or decays as you grow.

### How granular does the cost attribution need to be?
Enough to assign the bulk of your variable cost, mainly inference, to individual accounts. You do not need to the-penny accuracy. You need to tell a profitable customer from an unprofitable one and see the trend.

### What if fixing margin means raising prices on our best users?
Then you model it before diligence, not during. Knowing which accounts would churn at a higher price, and what that does to the blended number, is exactly the kind of command of your own economics that makes a raise easier.
