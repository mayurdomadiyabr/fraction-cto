---
title: Your burn multiple is an engineering decision too
slug: burn-multiple-engineering-decision
date: '2026-12-26T02:47:03.373Z'
category: Fundraising
excerpt: >-
  Series A investors read your burn multiple as a judgment signal. Much of what
  moves it is engineering: over-hiring, a stalled rewrite, and idle
  infrastructure.
description: >-
  Investors treat your burn multiple as a judgment signal. Here is how
  engineering choices move it and what to fix before you raise.
author: The founder of Fraction
readTime: 5
draft: false
---

Your burn multiple is net burn divided by net new ARR. If you burned 400k last quarter to add 200k of new annual recurring revenue, your burn multiple is 2. Investors use it as a fast read on whether you spend money like someone who respects it. What founders miss is how much of that number is set by engineering decisions nobody framed as spending.

I sit in the room when a founder is 60 days from a raise and the burn multiple looks worse than the story they want to tell. Almost every time, a chunk of it traces back to three or four engineering calls made months earlier without anyone doing the math.

## Where engineering quietly moves the number

The burn multiple is a ratio, so engineering hits both sides of it: the cash you spend and the revenue you fail to add because the team was busy with the wrong thing.

### Over-hiring ahead of the work

The most common one. A founder raises a seed round, feels behind, and hires four engineers in a quarter. Three months later two of them are still ramping and the roadmap has not moved faster, because the bottleneck was never raw headcount. Each senior engineer in a US market is 180k to 240k fully loaded. Add four and you have put roughly 800k of annual burn on the books before a line of their code has shipped revenue. The burn multiple absorbs all of it on the numerator and gets nothing back on the denominator for two quarters.

I wrote a longer version of this tradeoff in [a senior engineer costs a fifth of your seed round](/post-senior-engineer-cost-runway) if you are weighing a specific hire.

### The rewrite that outran its justification

A rewrite started for a real reason has a way of continuing for emotional ones. Six months in, two engineers are rebuilding something that already worked while new revenue features wait. That is pure numerator with zero denominator. When I audit this, I ask one question: what customer-visible thing is impossible on the current system? If the honest answer is "nothing, it would just be cleaner," the rewrite is burning your multiple for engineering taste.

### Infrastructure nobody turned off

Staging clusters left running. A data warehouse sized for a scale you do not have. Three observability vendors because each was added in a different incident and never consolidated. I have found 8k to 20k a month of this on startups with fewer than ten engineers. It is not the biggest line, but it is the one that makes an investor who reads your cloud bill quietly lower their estimate of your judgment.

## How investors actually see it in diligence

By the time technical diligence happens, the burn multiple is already in the data room. What diligence does is test whether the number is honest and whether it is about to get worse. The depth of that test rises sharply between stages, which I covered in [how deep diligence goes at seed versus Series A](/post-diligence-depth-seed-series-a).

A Series A investor who sees a burn multiple of 2.5 will look for the reason. If engineering spend is 55 percent of burn, they will want the engineering story to explain it: what shipped, what revenue it drove, and what the next dollar of engineering buys. If you cannot connect the spend to outcomes, they assume the multiple is structural rather than a phase, and structural inefficiency is what gets a round repriced or stalled.

They will also rebuild your numbers rather than take the deck at face value. If your internal metrics and your billing system disagree about revenue, the burn multiple they compute will not match yours, and the gap costs you more trust than the number itself. That exact failure mode is its own problem, which I wrote up in [investors will rebuild your metrics](/post-investors-rebuild-your-metrics).

## What to fix in the 90 days before a raise

You cannot retroactively change last quarter's spend, but you can change the trajectory the number is on and the story around it.

- Freeze net-new hiring until the current team is fully productive. A flat headcount quarter with rising revenue is the single fastest way to pull the multiple down.
- Put a deadline and a customer-visible goal on any rewrite, or stop it. A rewrite that ships something a customer asked for moves the denominator; one that only improves internal quality does not, during a raise.
- Spend one afternoon killing idle infrastructure. Turn off staging overnight, consolidate observability, right-size the warehouse. This is the cheapest multiple improvement available and it signals exactly the judgment investors are reading for.
- Tie every engineering dollar in your plan to a milestone. Investors fund milestones, not headcount. If you can say "this quarter of engineering spend unlocks the enterprise tier that moves us from 40k to 90k average contract value," the multiple stops being a liability and becomes evidence.

The point is not to starve engineering. It is to make sure every dollar it spends is visibly connected to revenue, so that when an investor divides one by the other, the number tells the story you want it to.

## FAQ

### What is a good burn multiple for a startup?
A rough industry read is that below 1 is excellent, 1 to 2 is good, 2 to 3 is reasonable at early stage, and above 3 invites scrutiny. Context matters more than the band: a 2.5 that is clearly a one-quarter investment in a shipped revenue feature reads very differently from a structural 2.5.

### Does cutting engineering always improve the burn multiple?
No. Cutting engineering lowers the numerator but can also stall the revenue features that grow the denominator, which makes the ratio worse a quarter later. Cut waste and premature hiring, not the work that ships revenue. I argue for cutting once and deliberately in [cutting engineering to extend runway](/post-cut-engineering-to-extend-runway).

### How do I explain a high burn multiple to investors?
Attribute it. Show which spend was a one-time investment, what revenue it is expected to drive and when, and what the forward multiple looks like once that revenue lands. Investors forgive a bad quarter they can see the reason for; they punish a bad number with no explanation.

If your burn multiple is about to go in front of investors and you are not sure what engineering is doing to it, that is a good thing to pull apart before diligence does. [Book a call](/book-a-call) and we can look at where your engineering spend is actually going.
