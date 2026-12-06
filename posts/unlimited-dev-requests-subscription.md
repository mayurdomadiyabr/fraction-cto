---
title: A flat monthly fee for unlimited dev requests. What is the catch?
slug: unlimited-dev-requests-subscription
date: '2026-12-06T06:27:18.260Z'
category: Pricing the work
excerpt: >-
  Unlimited development subscriptions promise any request for one fee. In
  practice it is one request at a time. Where the model fits and where it
  breaks.
description: >-
  Flat-fee unlimited development subscriptions: how they really work, what one
  request at a time means for your roadmap, and when to use one.
author: The founder of Fraction
readTime: 5
draft: false
---

The offer is simple. Pay one fixed fee a month, submit as many development requests as you like, pause or cancel anytime. The model started with design agencies and has spread to web and app development, and founders ask me about it because the pricing is so much easier to understand than an agency quote.

My short answer: unlimited means unlimited intake, not unlimited output. Almost every one of these services works through a queue, usually one or two active requests at a time. That makes them a good fit for a steady stream of small, independent tasks, and a poor fit for building a product, where the hard work is large, connected and full of decisions. Use one for the marketing site and the backlog of small fixes. Do not use one as your engineering team.

## How the model actually works

Read the terms of a few providers and the pattern is consistent. You add requests to a board. The provider works on one at a time, sometimes two or three on higher plans, and moves to the next when the current one is delivered. [This explainer from a tool vendor that serves these agencies](https://manyrequests.com/blog/unlimited-design-service) describes the same queue mechanic: as many requests as you want in the queue, one in progress at any moment.

So the real product is a fixed amount of capacity, roughly one person's attention, sold by the month. That is not a criticism. It is often an honest and useful thing to buy. But it means the question is never "how much can I ask for", it is "how big is one request, and how fast does the queue move".

## Where it breaks for product work

### Requests have to be small and independent

The model works when each request is a self-contained piece: a new landing page, a form that posts to your CRM, a bug in the pricing table. Product work is rarely like that. Adding team accounts to your app touches the data model, permissions, billing, the invitation emails and half the screens. You cannot submit it as one request, and you cannot sensibly split it into ten independent ones either, because each piece depends on decisions made in the others.

### Somebody has to decide what "one request" is

This is where the friction shows up. On a design subscription, the provider decides when a request is too big and splits it. That is reasonable for a poster. For software, the split is an architecture decision. If the provider makes it to keep their queue moving, the split optimises for their throughput, not your codebase.

### Nobody owns the system

Each request gets done. Nobody is accountable for how the requests fit together over six months: whether the database still makes sense, whether there are tests, whether the third developer to touch the checkout understood what the first two did. On a staffed team, that is the lead engineer's job. On a queue, it is nobody's.

### Continuity depends on who picks up the ticket

Some providers assign a dedicated developer. Others route tickets to whoever is free. Ask which. For a marketing site, rotation is fine. For an app, a different person every week means a lot of paid time spent re-reading code. It is the same ramp-up cost described in [your agency swapped your developer again](/post-agency-developer-rotation), just less visible because the fee does not change.

## Where it is genuinely good value

I recommend these services more often than you might expect from the section above, for the right work.

- The marketing site. Landing pages, blog templates, pricing page changes, SEO fixes. Small, independent, visible.
- A backlog of small product fixes once the core is stable, where an in-house engineer reviews and merges what comes back.
- Internal tools and scripts: a dashboard that reads from your database, a spreadsheet export, an integration between two SaaS tools.
- Bridging a quiet period. Pausing the subscription when there is no work is a real advantage over a retainer with a monthly minimum.

The common thread: either the work does not need architectural judgment, or someone on your side supplies it.

## How to evaluate one before you sign

1. Ask how many active requests your plan includes, and what the typical turnaround is for a request of the size you have in mind. Get an example of a request they would split.
2. Ask whether you get a dedicated developer or a shared pool.
3. Check who owns the code and where it lives. It should be pushed to your repository, under your account, from day one.
4. Ask what happens to work in progress when you pause or cancel.
5. Run a two-week trial with three real requests of different sizes. Time each one from submission to merged.

That trial tells you more than any sales call. My notes on [running an agency pilot](/post-agency-pilot) apply almost directly.

## A worked comparison

An illustrative composite: a founder is choosing between a dev subscription and a part-time contractor for the next quarter. The roadmap has a marketing site refresh, about 15 small fixes, and one large feature, usage-based billing.

The subscription handles the site and the fixes well; most are delivered within a few days each. The billing feature stalls. It is too big for one request, and the pieces the provider submits do not quite fit together because nobody designed the whole thing first. After six weeks the founder brings in a contractor for billing alone.

The better plan from the start would have been both: subscription for the small stream, a senior person for the one large feature, with that person reviewing what the subscription delivers. [Freelancer or agency for your MVP](/post-freelancer-or-agency-mvp) makes the same point: the choice is mainly about who manages the work, not who types it.

## Frequently asked questions

### Is "unlimited" misleading?

The word oversells it. You can submit unlimited requests; they are completed one or two at a time. Read it as a capacity subscription and compare it to what one developer's time would cost you.

### Can I build an MVP on a dev subscription?

You can build pieces of one, but someone still has to design the whole thing and decide how it fits together. Without that, you tend to get a set of finished tickets rather than a coherent product.

### How does this compare to a fractional CTO?

They solve different problems. A subscription supplies hands for well-defined tasks. A fractional CTO supplies the judgment about what to build and how, and can direct a subscription, a contractor or an agency. See [how the options compare](/comparison) or [book a call](/book-a-call) if you are weighing them.
