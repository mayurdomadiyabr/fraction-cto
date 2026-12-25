---
title: The monthly platform fee on your agency retainer
slug: agency-monthly-platform-fee
date: '2026-12-25T06:17:42.979Z'
category: Vendors
excerpt: >-
  Your agency adds a flat monthly platform fee on top of the build. Here is what
  it usually covers, when it is fair, and how to tell rent from real cost.
description: >-
  What an agency monthly platform or technology fee really pays for, when it is
  legitimate, and the questions that expose a rent-seeking line item.
author: The founder of Fraction
readTime: 5
draft: false
---

A monthly platform fee is a flat recurring charge your agency adds on top of the build or retainer, usually labeled "platform," "technology," "tooling," or "infrastructure." Sometimes it pays for something real you would otherwise buy yourself. Just as often it is rent on tools you will never own and cannot take with you. The fee is worth paying only when you can name exactly what it covers and what happens to that thing when the engagement ends.

I review agency contracts for founders every month, and the platform-fee line is one of the most common places where a few hundred dollars a month leaks out with nobody quite able to say why. It is rarely fraud. It is usually a default the agency applies to everyone, and a default you are allowed to question.

## What the fee is supposed to cover

Agencies run on shared infrastructure. The same project-management seat, CI pipeline, error-monitoring account, design-tool license, and internal component library get reused across every client. A platform fee is how an agency recovers a slice of that cost without itemizing twenty separate SaaS subscriptions on your invoice.

In that honest form, the fee is a bundling convenience. You are paying for a share of tools that genuinely make your build faster: a mature deployment setup, a staging environment, monitoring that catches errors before your users do. If the agency had to stand all of that up from scratch for your project alone, you would pay far more in hours than the fee costs you per month.

The problem is that "a share of our tooling" is unfalsifiable. You cannot see the agency's books, you cannot verify the headcount the cost is spread across, and the number was almost certainly set by what the market tolerates rather than by any cost you incurred.

## When a platform fee is fair

A fair platform fee passes three tests.

First, it maps to named tools or services, not a vague category. "Error monitoring, staging hosting, and your CI minutes, roughly $240 a month" is a fee you can reason about. "Platform and technology, $900 a month" is not.

Second, it is proportional to your project. A two-developer build does not consume the same infrastructure as a twelve-person program, so a flat fee that ignores your size is a flag. If every client pays the same $750 regardless of scope, you are subsidizing someone larger.

Third, and most important, it does not create lock-in. The real test is what happens on the last day. If the monitoring, the repositories, the cloud account, and the deployment pipeline are all in accounts you own, the fee bought you a service. If they live inside the agency's accounts and vanish when you leave, the fee bought you a dependency. That second case is the same trap as [letting an agency host your product on their own servers](/post-your-agency-hosts-your-product-on-their-servers), and it costs far more than the monthly line item suggests.

## When it is just rent

The rent-seeking version has a few tells.

The fee is a percentage of your total spend rather than a cost. A fee that rises automatically as your build grows is not tracking any real tooling cost; it is a second margin stacked on top of the hourly rate. That is closer to how [third-party costs get marked up](/post-agency-markup-pass-through-costs) than to a genuine platform charge, and it deserves the same scrutiny.

The fee survives the build. Your project ships, the team rolls off, and the platform fee keeps billing at full rate for a "maintenance platform" that is really just the agency keeping a meter running on infrastructure you could host for a fraction of the cost.

The fee is non-negotiable and unexplained. A fair agency will happily break the number down because they can. An agency that treats the question as rude is telling you the number will not survive daylight.

## How to handle it before you sign

Ask for the itemization in writing before the contract, not after. The request is reasonable and the answer is diagnostic: a clear breakdown means the fee is real, deflection means it is padding.

Ask who owns each underlying account. Insist that your cloud, your repositories, your domain, and your error monitoring are provisioned in your name from day one, with the agency added as a collaborator. This single change turns most of the lock-in risk off and usually survives the whole relationship.

Put an end date on it. Separate the fee that applies during active development from any fee that would continue into maintenance, and set the maintenance number explicitly rather than letting the build-phase fee roll on by inertia.

If you want help reading a specific proposal before you commit, that is exactly what a [contract and spend teardown](/teardown) is for. A founder who cannot evaluate the fee alone is not the exception; it is the normal case, and it is cheap to fix with [one call before you sign](/book-a-call).

## FAQ

### Is a platform fee a scam?
Usually not. It is most often a lazy default rather than a dishonest one. The fee becomes a problem when it is vague, scales with your spend instead of a real cost, or quietly outlives the build. Ask for the breakdown and the honest version appears quickly.

### What is a reasonable platform fee for a small build?
There is no single right number, because it depends entirely on which tools are bundled. The better frame is proportion: the fee should be a small fraction of your monthly development cost and should map to services you can name. If it is a large flat number no matter how small your team is, question it.

### Can I just buy the tools myself and skip the fee?
Often, yes, and you should ask. If the "platform" is a handful of SaaS subscriptions, provisioning them in your own accounts removes the fee and the lock-in at once. The agency keeps collaborator access, you keep ownership, and your pricing gets simpler to reason about.

### What should the fee look like after launch?
Much smaller, or gone. Active development consumes more infrastructure than a shipped, stable product. If the maintenance-phase platform fee matches the build-phase fee, you are paying development rates for a service that no longer costs development money.
