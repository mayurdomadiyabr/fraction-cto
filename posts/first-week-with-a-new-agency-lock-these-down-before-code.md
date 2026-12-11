---
title: 'First week with a new agency: lock these down before code'
slug: first-week-with-a-new-agency-lock-these-down-before-code
date: '2026-12-11T04:26:42.893Z'
category: Vendors
excerpt: >-
  The cheapest time to fix a vendor relationship is before the first line of
  code. Here is what to settle in week one so the hard moments stay cheap.
description: >-
  The first week with a new dev agency sets the terms for everything after. The
  access, definitions, and cadence to lock down before any code gets written.
author: The founder of Fraction
readTime: 5
draft: false
---

You signed the contract, everyone is excited, and the agency wants to start building Monday. The temptation is to let them - momentum feels like progress. But the first week is the only time you have full leverage and zero sunk cost, and it is the cheapest moment you will ever get to set the terms that decide whether the next six months go well. Once code exists, every one of these conversations gets harder.

Short answer: before the first feature ships, lock down four things - who owns the code and accounts, what done means, how you will see progress, and what happens if it ends. None of this is about distrust. It is about settling the predictable friction points while they are still abstract, because every one of them turns into a fight later if you leave it unsaid now.

## Own the accounts from day one

The most expensive mistake founders make with a new agency is letting the agency create everything under its own accounts "to move fast," then spending months prying it back. Settle ownership before any setup happens.

- The code repository is created under your organization, and the agency is added as a collaborator - not the other way around. You are an admin; they are not the sole admin.
- Cloud infrastructure, the domain, and any app store listing are registered in your name and billed to your card, with the agency granted access. [Owning the app store account yourself](/post-agency-owns-app-store-account) is not a detail; it is the difference between shipping an update and being locked out of your own listing.
- A shared, documented place for credentials and keys, so nothing lives only on a developer's laptop.

This costs nothing in week one and is nearly impossible to retrofit cleanly once a build is underway. Do it first, before the first commit, not after the first dispute.

## Agree on what done means

Most vendor conflict traces back to a word nobody defined: done. To the agency, done often means the code is written. To you, it means the feature works, in production, for a real user. Those are weeks apart, and the gap is where deadlines quietly disappear.

Settle it in week one. Write down, in plain language, what you have to be able to do for a feature to count as complete: click it, on a staging link, as a user, with the obvious edge cases handled. Agree that a ticket is not closed until you have seen it work. This single definition prevents the most common slip, where a project is reported 90 percent done for a month because "done" meant something softer than you assumed.

### Separate the scope from the estimate

While you are defining done, pin down how changes are handled. New requests are inevitable; what matters is that both sides know in advance whether a change adjusts the timeline, the price, or both. Leaving this vague is how a fixed quote quietly inflates - the exact mechanism behind [the fixed bid that becomes 60 percent more](/post-fixed-bid-trap). You do not need a rigid process. You need a shared expectation that scope changes get named and priced, not absorbed silently and billed later.

## Set the cadence before you need it

Decide now how you will see progress and how often, so the first slip is visible instead of buried. Agree on a weekly check-in built around working software - a link you can click - rather than a status slide. Agree on who your point of contact is and what response time is normal. Agree that blockers get raised the day they appear, not at the next meeting.

Setting this in week one, when everyone is cooperative, means that when a hard week comes - and it will - the structure for surfacing it already exists. You are not trying to invent accountability mid-crisis; you are relying on a rhythm you both signed up for while things were calm.

## Write down how it ends

The conversation nobody wants in week one is the one about week twenty-six. Have it anyway, briefly. Agree on what handoff looks like if the engagement ends: that the code is documented well enough for another team to pick up, that access reverts cleanly to you, that there is a notice period on both sides. A vendor who balks at a reasonable exit conversation at the start is showing you something useful while it is still free to learn.

This is not pessimism. A clean exit agreed up front makes the whole relationship healthier, because neither side is holding the other hostage. It is the same logic as a prenup: you write it precisely because you hope never to use it. If you want a model for what a fair arrangement looks like before you commit, our [comparison of engagement models](/comparison) lays out the tradeoffs plainly.

## How I run a kickoff

When I onboard a founder with a new agency, week one is not about features. It is a short checklist: accounts and repo under the founder's name, a written definition of done, a scope-change rule, a weekly cadence around clickable software, and a one-paragraph exit understanding. It takes a couple of hours and a bit of mild awkwardness, and it removes most of the fights that would otherwise show up in month three. The agencies worth working with appreciate it, because clear terms protect them too. If you are about to start with a new vendor and want that checklist run with you, [book a call](/book-a-call) before you let them start building.

## FAQ

### Why does the first week with an agency matter so much?

It is the only point where you have full leverage and no sunk cost. Ownership, definitions, cadence, and exit terms are all easy to set before code exists and painful to change afterward. Settling them in week one makes every hard moment later cheaper to handle.

### What should be in my name, not the agency's?

The code repository, cloud infrastructure, the domain, any app store listing, and the credentials to run and deploy the product. Register these under your organization and grant the agency access, rather than letting them create everything under their accounts and handing it back later.

### How do I define done with a vendor?

In plain language, tied to what you can verify: a feature is done when you can use it on a staging link, as a real user, with the obvious edge cases handled - not when the code is written. Agree that a ticket stays open until you have seen it work.

### Should I really discuss ending the relationship at the start?

Yes, briefly. Agree what handoff looks like, that access reverts cleanly, and that both sides have a notice period. A clean exit agreed up front keeps either party from holding the other hostage, and a vendor who refuses a reasonable exit conversation is telling you something worth knowing early.
