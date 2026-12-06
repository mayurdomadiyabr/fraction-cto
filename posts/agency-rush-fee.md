---
title: Your agency wants a rush fee to hit your launch date
slug: agency-rush-fee
date: '2026-12-06T06:27:18.023Z'
category: Pricing the work
excerpt: >-
  A rush premium of 25 to 50 percent buys overtime or extra people. Neither
  reliably buys speed. What to check before paying it, and what to cut instead.
description: >-
  Your dev agency wants a rush fee to hit a launch date. What the premium
  actually buys, when it is worth paying, and the cheaper fix that usually
  works.
author: The founder of Fraction
readTime: 6
draft: false
---

The launch date is fixed, a conference, an investor demo, a customer go-live, and the agency says the current plan lands three weeks late. They can make the date, they say, for a rush premium. Often it is pitched as a percentage on top of the remaining work, 25 to 50 percent is a common ask in my experience, or as a flat fee.

My short answer: before you pay a rush fee, find out exactly what it buys. A rush premium pays for one of two things, people working longer hours or more people joining the project. Longer hours buy a short burst at the cost of quality. More people, late in a project, often slow it down. The cheaper fix is almost always to cut scope until the date is realistic, and pay a rush fee only for a narrow, well-defined piece of work.

## What the premium actually pays for

Ask the agency directly: if I pay this, what changes on Monday? There are only a few honest answers.

### Overtime from the current team

The same developers work evenings and weekends. This is the most effective option for a short sprint of two or three weeks, because nobody has to be onboarded. It is also the most fragile. Tired developers write more bugs, skip tests, and take shortcuts they would not take at 11am. You pay the premium now and pay again in the month after launch, fixing what the sprint broke.

### Adding people

The agency moves more developers onto your project. This is where Fred Brooks's observation from 1975 still applies: adding people to a late software project tends to make it later. The [Wikipedia summary of Brooks's law](https://en.wikipedia.org/wiki/Brooks%27s_law) captures the two reasons. New people need time to become productive, and the cost of coordination grows as the team grows. Someone joining your codebase in week ten spends their first week asking questions of the people you most need writing code.

The law is not absolute. Adding a person who already knows a similar system, to a piece of work that splits cleanly, can help. A second developer who only builds the admin screens while the core team finishes the checkout is a reasonable use of extra hands. A second developer dropped into the checkout code is not.

### Reprioritising other clients

Sometimes the honest answer is that your project moves up the agency's queue. Their people stop working on someone else's product to work on yours. That can genuinely speed things up, but notice what you are paying for: you are paying to get the attention you probably assumed you already had.

## Why the project is late matters more than the fee

Before negotiating the premium, find out why the original plan slipped. The reason changes what you should do.

If the work grew because you added features, that is on you, and a fee or a scope cut is fair. My notes on [change order fees](/post-agency-change-order-fees) cover how to tell real scope growth from re-billed estimates.

If the estimate was simply wrong, the agency underpriced the job and is now asking you to fund the gap. You can pay, but you are entitled to push back, especially on a fixed-bid contract. The pattern in [the fixed bid that quietly becomes 60 percent more](/post-fixed-bid-trap) often starts exactly here.

If the agency has been missing deadlines all along, a rush fee will not fix it. The cause is usually how they run the project, not how many hours they have. [What a missed deadline tells you](/post-agency-missed-deadline) is a better read than any premium.

## The cheaper fix: cut scope until the date is real

In most launches I have been close to, the date mattered and the full feature list did not. A demo needs the three screens the investor will see working perfectly. A conference launch needs signup, the core action, and a way to pay. The settings page, the second integration, the admin dashboard and the dark mode can ship two weeks later and nobody at launch will notice.

Here is how I run the cut, usually in a single 60-minute meeting with the agency lead.

1. List every remaining piece of work with the agency's estimate in days.
2. Mark each item: must work on launch day, can be manual on launch day, or can wait.
3. For "can be manual", decide who does it by hand. Refunds, account changes and onboarding emails are common candidates; a founder can handle them for a few weeks.
4. Add up only the "must work" items. If they fit before the date with a margin of 20 percent or so, you do not need a rush fee.
5. If they still do not fit, the rush fee is now for a small, named list of work, and you can price it properly.

That last step is the key. A rush fee on "the rest of the project" is open-ended. A rush fee on "finish checkout and email receipts by the 14th" is something you can hold an agency to.

## When paying the premium is the right call

Sometimes it is. Pay it when:

- The date has real money attached, a signed customer go-live or a contract penalty, and the cost of missing it is clearly larger than the fee.
- The remaining work is narrow and the current team already knows it, so overtime buys speed rather than chaos.
- The premium is tied to delivery. A clause I like: the premium is paid only if the named items are live and pass the agreed acceptance checks by the date. If they miss, you pay the normal rate.
- You have budgeted for a stabilisation period after launch, a week or two of bug fixing at normal rates, rather than assuming the rushed code is finished.

## A worked example

An illustrative composite: a founder has a customer go-live in four weeks. The agency estimates seven weeks of remaining work and offers to hit the date for a 40 percent premium on those seven weeks.

The scope meeting finds that three of the seven weeks are reporting screens the customer will not use in the first month, and one week is an integration that can run as a nightly manual export. That leaves three weeks of must-have work, which fits in four weeks without overtime. The founder pays no premium, ships on time, and schedules the reporting work for the month after. The 40 percent would have bought speed on features nobody needed yet.

## Frequently asked questions

### Is a rush fee normal?

Yes, many agencies charge one, and a premium for genuinely compressed work is reasonable. What is not reasonable is paying it without knowing what it buys or why the project is late.

### How much should a rush premium be?

There is no standard. I see asks from 25 to 50 percent. More useful than the percentage is limiting what it applies to: a small named list of work, with payment tied to delivery.

### Will adding developers speed up my late project?

Rarely, if they join the hardest part of the codebase late in the project. Sometimes, if they take a separate, cleanly divided piece of work. Ask the agency which one it is.

### Should I ask a fractional CTO to review the plan?

If the date matters, it is one of the highest-value hours you can buy. An outside lead can tell you which items are really required and whether the estimate is believable. See [how Fraction works](/how-it-works), or [book a call](/book-a-call) with your plan and the agency's estimate in hand.
