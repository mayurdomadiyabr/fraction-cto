---
title: When to kill a feature instead of maintaining it
slug: when-to-kill-a-feature
date: '2026-12-16T04:00:48.997Z'
category: Decisions
excerpt: >-
  Founders schedule launches and never schedule funerals. Here is how to decide
  when a feature should be killed, and how to kill it without burning trust.
description: >-
  The carrying cost of features, the signals a feature should go, and a safe,
  staged way to sunset the ones that no longer earn their keep.
author: The founder of Fraction
readTime: 5
draft: false
---

Every feature you ship is a pet you have to feed. Founders celebrate launches and almost never schedule funerals, so products accumulate features the way a garage accumulates boxes: quietly, until you cannot park the car.

The decision to kill a feature is harder than the decision to build one, because killing feels like admitting a mistake. It is not. It is the normal maintenance of a product that is still alive.

## Features have a carrying cost you are already paying

A feature that nobody uses is not free just because it already exists. You are paying for it every week:

- Engineers read around it, test it, and keep it working through framework and dependency upgrades.
- It widens your security and privacy surface. Every endpoint, every stored field, and every integration is something that can leak or break.
- It clutters the interface, which quietly lowers conversion on the things that do matter.
- It appears in support, onboarding, and documentation, costing attention from people who are not engineers.

I once watched a team spend two sprints making a reporting export survive a library upgrade. Fewer than ten accounts had ever used it. Two sprints is real money at a ten-person company, spent to preserve something the market had already ignored.

## The signals that a feature should go

You do not need a dashboard full of charts. You need honest answers to a short list.

Kill, or seriously consider killing, a feature when:

- Usage is near zero after a fair trial. Not launch week; a few months with the audience who was supposed to want it.
- The people using it are not the people you are building the company for. A feature loved by ten free users and ignored by every paying one is a distraction wearing a disguise.
- It generates support and maintenance out of proportion to its value.
- It blocks or complicates something you know you need to build next.
- It only exists because one loud customer or one past deal demanded it, and that customer is gone or no longer strategic.

The hardest case is the feature with a few passionate users. That is where founders freeze. The answer is not "never remove anything someone likes". It is to count the cost on both sides honestly, which most teams never do because the carrying cost is invisible until you add it up.

## Killing well is a process, not a delete key

Removing a feature badly burns trust faster than the feature ever earned it. The craft is in the sequence, and it mirrors how you would run any [reversible decision made in stages you can roll back](/post-reversible-decisions).

A sane sunset looks like this:

1. Stop the bleeding. Hide the feature from new users and remove it from navigation and marketing. Measure who still uses it with it out of the spotlight.
2. Tell the people who use it, directly, with a date and an alternative if one exists. Silence is what makes removals feel like betrayals.
3. Make the data exportable. If the feature held customer data, let them take it with them. This is both decent and, in many cases, legally required.
4. Remove the code and the stored data on the date you promised, and actually delete it from the codebase rather than leaving it commented out to rot.
5. Watch for a short window for anything that depended on it in ways you did not expect.

Each step is reversible until the last one. That is the point. You are not gambling the relationship on a single irreversible move.

This is the same muscle as paying down [technical debt deliberately rather than all at once](/post-triage-technical-debt): you are choosing, on purpose, to spend effort now to lower the cost of everything you do later.

## Why teams avoid it, and how to get unstuck

The real blocker is rarely technical. It is that killing a feature feels like a referendum on the judgment that created it. So the feature stays, and the next one stays, and the product slowly becomes a museum of old bets.

The way out is to make sunsetting routine rather than dramatic. Put a recurring item on the roadmap: once a quarter, review the least-used features and decide, explicitly, keep or kill. When it is a scheduled decision instead of an accusation, the emotion drains out and the math wins.

A product that never removes anything is not richer. It is just heavier, and the weight is carried by the same small team that is trying to find the next thing that works.

## FAQ

### How long should I wait before killing a new feature?
Give it a fair trial with the audience it was built for, usually a few months, not a launch week. If adoption among your target users is still near zero after that, the feature answered a question nobody was asking.

### What if a small number of paying customers rely on it?
Then it is a support and communication problem, not a surprise deletion. Give them a clear timeline, an alternative or an export, and in some cases a path to keep it. The point is a deliberate, announced wind-down, not keeping dead weight forever.

### Does removing features hurt our SEO or indexed pages?
It can, if the feature had public, indexed URLs that earn traffic. Redirect those pages to the closest living equivalent rather than letting them return a 404, and only remove content that genuinely earns nothing.

### How do I decide between killing a feature and fixing it?
Ask whether the low usage is a quality problem or a demand problem. If people try it and bounce, it may be fixable. If people never try it despite knowing it exists, the demand is not there, and fixing it is just polishing something the market declined.

If your product has quietly turned into a museum and you want help deciding what to keep, [book a call](/book-a-call) and we will go through it feature by feature.
