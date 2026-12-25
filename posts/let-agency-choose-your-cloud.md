---
title: Should you let your agency pick your cloud?
slug: let-agency-choose-your-cloud
date: '2026-12-25T06:17:45.614Z'
category: Vendors
excerpt: >-
  Your agency offers to host on the cloud they know best. Convenient now, costly
  to unwind later. Here is what to decide before they deploy anything.
description: >-
  What it costs you later when your build agency picks and owns your cloud
  setup, and how to keep hosting in your name from day one.
author: The founder of Fraction
readTime: 5
draft: false
---

When your agency offers to set up hosting on the cloud they know best, the convenient answer now is expensive to unwind later. Letting the agency pick and own your cloud is fine as a technical recommendation and a problem as an ownership arrangement. The rule that protects you is simple: the agency can choose the provider, but the account, the billing, and the keys must be in your name from day one.

I set this up correctly for founders at the start of a build and clean it up for founders at the end of one, and the second job is far more expensive than the first. The cloud decision looks like a technical detail during kickoff. It is really a control decision, and it is cheapest to get right before any code is deployed.

## Why agencies push their own cloud

The agency's preference is usually honest and self-interested at the same time. They know one provider well, their deployment tooling is built around it, and standing your project up there is faster for them than learning your preference. That speed is real and some of it benefits you.

The self-interest is that hosting inside the agency's own account makes you easier to keep. If the cloud account, the DNS, the deployment pipeline, and the environment variables all live under their roof, leaving means untangling all of it, and untangling is friction that favors renewal. None of this requires bad intent. It is just the path of least resistance pointing in the agency's direction.

The provider recommendation itself is often sound. The ownership default that comes bundled with it is the part to refuse.

## What it costs you later

The bill is one problem. When the agency owns the cloud account, you pay for your own infrastructure through their invoice, frequently with a margin added, and you cannot see the underlying usage to know whether it is reasonable. That is the same dynamic as any [marked-up pass-through cost](/post-agency-markup-pass-through-costs), except here it hides the single largest run cost you have.

Lock-in is the bigger problem. If your production environment lives in the agency's account, your product is a tenant in their house. You cannot move without their cooperation, you cannot bring in a second vendor without going through them, and if the relationship sours you are negotiating with leverage entirely on their side. The extreme version is [the agency that hosts your product on their own servers](/post-your-agency-hosts-your-product-on-their-servers), where leaving means a migration you may not be technically equipped to run.

The quiet problem is continuity. If the agency has a billing lapse, a dispute with the provider, or simply goes quiet, your production environment is exposed to a risk you did not take on knowingly and cannot control. Your uptime should never depend on a third party paying a bill you never see.

## How to keep control from day one

Open the cloud account yourself, in the company's name, on the company's payment method. Let the agency choose the provider and the architecture, then add their engineers as collaborators with the access they need. You own the root; they get the keys to the rooms they work in. This one step removes most of the risk above and costs nothing at kickoff.

Own the perimeter accounts too. Your domain registrar, your DNS, and your source repositories belong in your accounts for the same reason, with the agency invited in. These are the handful of accounts that, if you own them, make any future handoff a routine event rather than a hostage negotiation. The same logic that says to [lock down repository access during a build](/post-agency-repo-access-during-build) applies to the cloud account that the build deploys into.

Separate infrastructure cost from labor on the invoice. You should pay the cloud provider directly for usage and pay the agency for their work, as two distinct lines. Bundling them hides the number that grows fastest as you scale and removes any check on it.

Write the exit into the start. The kickoff is when you have the most leverage, so that is when to agree what a clean handoff looks like: accounts already in your name, documented deployment steps, and no dependency that only exists inside the agency's walls. If you want a second opinion on an agency's proposed setup before you sign, [a short review of exactly these ownership points](/book-a-call) is one of the highest-return calls you can make early in a build.

## FAQ

### Should I overrule the agency's cloud recommendation?
Usually not. The provider and architecture choice is where their expertise is genuinely worth something, and fighting it on preference wastes goodwill. Accept the technical recommendation and insist only on ownership: your account, your billing, their access. Those are different decisions, and you only need to win the second one.

### Is it really a problem if the agency hosts it during the build?
A temporary agency-owned staging environment during active development is a minor, common convenience. The line to hold is production and the accounts of record. Even in the build phase, your cloud account, domain, and repositories should be yours, so that going live never depends on a migration out of someone else's house.

### What if the account is already in the agency's name?
Move it, and treat it as a priority rather than a someday task. Most providers support transferring ownership or migrating resources into a new account you control, and the agency should cooperate as a matter of course. If they resist the transfer, you have learned something important about the relationship while the stakes are still low.

### How do I know what accounts I should own?
The short list is: the cloud provider account, the domain registrar, the DNS, the source repositories, and any critical third-party service your product depends on to run. If any of those lives only inside the agency's accounts, that is your next task. Ownership of this handful of accounts is the difference between a clean exit and a trapped one.
