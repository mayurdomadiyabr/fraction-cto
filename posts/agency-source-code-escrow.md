---
title: Should you ask your dev agency for source code escrow?
slug: agency-source-code-escrow
date: '2026-12-18T03:16:03.551Z'
category: Vendors
excerpt: >-
  Escrow is sold as cheap insurance against a vanished agency. For most
  startups, owning the repository already covers it. When escrow is worth it,
  and when it is theater.
description: >-
  When a startup should ask a dev agency for source code escrow, what it
  protects, what it does not, and the free alternative.
author: The founder of Fraction
readTime: 5
draft: false
---

A founder read a horror story: an agency went under, the final invoice bounced, and the client could not get the last two weeks of work out of the agency's private servers. Now they want source code escrow written into their build contract. It sounds like cheap insurance. Sometimes it is. More often, for an early-stage startup, it is protection against a risk you can close for free, sold to you as a product with a monthly bill.

Here is the honest version. Escrow is a deposit of your source code with a neutral third party who releases it to you if a defined event happens, usually the agency's bankruptcy or a failure to deliver. It was designed for a world where a vendor shipped you compiled software and kept the source locked in their building. That is not how a modern custom build works, and the mismatch is the whole point.

## What escrow actually protects, and what it does not

Escrow protects you against one narrow thing: losing access to code that only the agency holds. If the only complete copy of your product lives on the agency's machines, and the agency vanishes, you have a real problem, and escrow is one answer.

But escrow does nothing about the problems founders actually hit. It does not give you code you can run. It does not mean the deposited copy builds, or that it matches what is in production, or that anyone documented how to deploy it. A deposit made at contract signing and never updated is a snapshot of an empty repository. I have seen a release come through and the client still could not stand the thing up, because escrow verifies that a file was deposited, not that the file is your working product.

It also does not settle ownership. If your contract does not assign the intellectual property to you, escrow just hands you a copy of code you may not have the right to use. Those are two separate clauses. Get the assignment right first. A reasonable assignment carves out the agency's pre-existing tools, libraries, and open-source components, and gives you everything built specifically for you.

### The cheaper protection you probably skipped

Almost everything escrow promises, you get for free by holding the repository yourself from day one. Your product should live in a Git repository that you own, on an account you control, with the agency invited as collaborators. Continuous integration should build and deploy from that repository, not from someone's laptop. If that is true, you already have a current, complete, buildable copy at all times. There is nothing left for an escrow agent to hold that you do not already hold.

If your agency resists giving you the repository during the build, that is the real finding, and it is worth more than any escrow clause. I wrote about why when [an agency will not give you the code while they build](/post-agency-repo-access-during-build). The resistance tells you how a bad ending would go.

## When escrow is still worth it

There are cases where escrow earns its keep. If the agency genuinely cannot expose the full environment, for example a regulated or on-premise system where they hold infrastructure you cannot touch, a deposit of that configuration is reasonable. If a specific, named person holds knowledge that is not in the repository, escrow of documentation can be a backstop. And if you are the vendor and an enterprise customer demands escrow of your product, that is a normal procurement ask you usually say yes to; that is a different situation, which I covered in [what to do when a customer wants source code escrow](/post-customer-wants-source-code-escrow).

If you decide to use it, negotiate three things and only three things.

- **What is deposited.** Not just source. The full repository, build scripts, environment configuration, and a short runbook. Code with no way to run it is not protection.
- **What triggers release.** Bankruptcy, insolvency, a missed-delivery threshold, or ceasing to trade. Make the triggers objective so you are not arguing about interpretation during a crisis.
- **How the deposit stays current.** A stale deposit is the most common failure. Require automatic deposits on a schedule, tied to your repository, or the clause is theater.

Timing matters. Escrow is easy to agree at the contract stage and a fight to add mid-project, because by then the agency has leverage and you are asking for a favor. If you want it, ask before you sign, alongside the IP assignment and the handoff terms.

### What it costs

Third-party escrow is a real line item. Self-service plans from escrow providers commonly start around 139 dollars a month, and managed or verified tiers run higher, often from a couple of hundred dollars a month, before any verification testing that confirms the deposit actually builds. For a seed-stage company, that is a recurring cost to protect against an event that holding your own repository already prevents. Spend it only when you cannot hold the environment yourself.

## The fractional CTO read

When a founder asks me about escrow, I ask one question back: do you own the repository and does production deploy from it? If yes, you do not need escrow, you need to stop worrying about this and fix the ownership clause if it is weak. If no, escrow is a bandage on a wound you should not have. Fix the access first. Escrow second, and only for the piece you genuinely cannot hold.

The deeper pattern is that founders reach for a contract clause when what they need is operational control. The clause feels safe because it is written down. Control feels like work because you have to set it up. But a signed escrow agreement with a stale deposit will fail you in exactly the moment you were counting on it, and a repository you own will not. If you want a second opinion on your build contract before you sign, you can [book a call](/book-a-call) and we will read the access and ownership terms together.

## FAQ

### Is source code escrow the same as owning my code?
No. Escrow is about access during a vendor failure. Ownership is a separate intellectual-property assignment clause. You can have escrow and still not own the code, or own the code and not need escrow. Fix the assignment first.

### My agency already has me on the GitHub repo. Do I still need escrow?
Almost certainly not. If you own the repository, the agency are collaborators, and production deploys from that repository, you already hold a current, complete, buildable copy. There is nothing escrow would add.

### What is the single most common way escrow fails?
A stale deposit. The code is deposited once at signing and never again, so when a release finally triggers you receive an old or empty snapshot. If you use escrow, automate the deposits against your live repository.

### When should I bring it up with the agency?
At the contract stage, before you sign, alongside the IP assignment and a handoff plan. Adding escrow mid-project is a negotiation you will usually lose.
