---
title: New state privacy laws hit January 1. Do they apply to you yet?
slug: new-state-privacy-laws-january-2027
date: '2026-12-19T07:17:54.087Z'
category: Notes
excerpt: >-
  Two new state privacy laws take effect January 1, 2027. For most pre-seed to
  Series A startups they do not apply yet, but the thresholds are falling. What
  to build now.
description: >-
  New state privacy laws take effect January 1, 2027. Whether they apply to your
  startup yet, and the data basics to build before the thresholds fall.
author: The founder of Fraction
readTime: 7
draft: false
---

Short answer: if you are a pre-seed to Series A startup, the two new comprehensive state privacy laws that take effect on January 1, 2027, almost certainly do not apply to you yet. Louisiana's law reaches businesses with more than $25 million in revenue or personal data on at least 75,000 Louisiana residents; Oklahoma's reaches those handling data on at least 100,000 Oklahoma consumers, or 25,000 if most of your revenue comes from selling data. Most early startups are well under those lines. The reason to pay attention anyway is that the thresholds across the country keep falling, and the work to be ready is small if you start now.

I get a version of this question every December from founders who saw a law-firm alert and assumed they were about to be out of compliance on January 1. Usually they are not. But "you are fine for now" is only half an answer, and the useful half is what to build in the quiet weeks before the thresholds catch up with you.

## What is actually changing on January 1

Two states bring comprehensive consumer privacy laws into force on the first of the year. Louisiana's Data Privacy Act (SB 386) and Oklahoma's Consumer Data Privacy Act (SB 546) both take effect January 1, 2027, joining the growing state patchwork. Neither applies retroactively, and both put enforcement with the state attorney general rather than giving consumers a private right to sue.

The detail that matters for a small startup is the applicability threshold, because that is what decides whether a law touches you at all.

- Louisiana applies to businesses operating in the state that either clear $25 million in annual revenue or process personal data on at least 75,000 Louisiana residents, per summaries from firms like [Benesch](https://www.beneschlaw.com/insight/the-privacy-patchwork-grows-alabama-louisiana-oklahoma-and-vermont-join-the-compliance-landscape/) and [Wiley](https://www.wiley.law/alert-State-Privacy-Patchwork-Expands-Again-Preparing-for-2027).
- Oklahoma applies to controllers handling data on at least 100,000 Oklahoma consumers, or at least 25,000 consumers when more than half of gross revenue comes from selling personal data. One firm reads the Oklahoma test as requiring both conditions rather than either, so the statute is worth checking with counsel if you are near the line.

A pre-seed company with a few thousand users spread across the country is not processing the personal data of 75,000 residents of any single state. That is why the honest read for most early startups is: not yet.

### Why "not yet" is the wrong place to stop

The threshold story does not hold still. States that already have laws keep lowering the bar. Delaware, for example, is reported to be dropping its applicability threshold to 10,000 consumers, a level a healthy Series A SaaS product can cross without noticing. Add a few years of growth and a few more states, and the company that was comfortably exempt becomes in-scope in several places at once, often in the middle of something more urgent like a raise or a big customer deal.

The trap is treating privacy readiness as a compliance event you schedule when a law finally applies. By then you are retrofitting it into a codebase and a data model that were never built for it, under a deadline, which is the most expensive way to do it.

## What a small startup should build now

Here is the part a fractional CTO actually owns. None of this is legal work, and none of it requires you to be in scope for any particular law. It is data hygiene that makes you ready for whichever threshold you cross first, and it happens to make your product easier to reason about regardless.

Start with a data inventory. Write down, in one document, what personal data you collect, where it lives, which third parties you send it to, and why. Most early teams cannot produce this on request, and every privacy regime on earth assumes you can. An afternoon with your schema and your vendor list gets you ninety percent of the way there.

Build a deletion and access path before anyone demands one. The common thread across these laws is a consumer's right to see their data and to have it deleted. If honoring that today means a frightened engineer running manual SQL against production, you have a problem waiting to happen. You do not need a self-service portal; you need a documented, repeatable procedure a single person can follow. This is closely tied to deciding [whether you need a formal data retention policy yet](/post-data-retention-policy-yet), because you cannot delete on request what you never decided to stop keeping.

Make your privacy policy match your code. The fastest way to turn a minor issue into a real one is to promise something in your policy that your system does not do, or to quietly collect something the policy never mentions. That gap is exactly what diligence and regulators look for, and I wrote separately about why [a privacy policy that contradicts your code](/post-privacy-policy-code-mismatch) is a trust problem long before it is a legal one.

### Opt-out signals and the ad-funded edge case

One nuance worth flagging: the laws differ on whether you must honor browser-level opt-out preference signals, and some newer regimes require it while Oklahoma's does not. If your product monetizes through advertising or data sharing, this is the provision most likely to touch your revenue, and it is worth understanding early. If you are a straightforward subscription SaaS that does not sell data, it is far less pressing. Knowing which bucket you are in is itself the useful step.

### Do not over-hire for this

The other overreaction I see is a founder reading one alert and deciding they need a dedicated privacy hire or a six-figure compliance platform. At your stage you almost certainly do not. The sensible version is a named owner, a short checklist, and the data inventory above. If you are genuinely wondering about the heavier roles, that is a specific decision with its own tradeoffs, and I covered [whether you need a data protection officer yet](/post-data-protection-officer-yet) rather than defaulting to the expensive answer.

## The pattern underneath

Privacy law is following the same curve as security did a decade ago: a patchwork that starts at the enterprise and marches steadily downmarket until it reaches you. The companies that handle it calmly are the ones that built the basic capabilities while they were still exempt, so that crossing a threshold is a paperwork change, not an engineering fire. The ones that panic are the ones who waited for a law to apply before thinking about their own data.

None of this is legal advice, and when you are actually in scope you will want a privacy lawyer for the specifics. But the technical readiness is yours to own, and the two weeks around the holidays are a good time to do the unglamorous inventory work while nothing else is moving. If you want a second read on where your current data setup would raise questions, that is the kind of thing a short [technical teardown](/teardown) is built for, and if you would rather talk it through, a [call to map your privacy and data readiness](/book-a-call) will save you more than another week of reading law-firm alerts aimed at companies ten times your size.

## FAQ

### Does my seed-stage startup have to comply with the Louisiana or Oklahoma laws on January 1?

Almost certainly not, if you are below their thresholds (Louisiana: $25M revenue or 75,000 Louisiana residents; Oklahoma: 100,000 Oklahoma consumers, or 25,000 with majority data-sale revenue). Confirm your own numbers, and check with counsel if you are close.

### If I am exempt, why do anything at all?

Because thresholds keep falling and states keep adding laws, so the question is when you cross a line, not whether. Building a data inventory and a deletion process now is cheap; retrofitting them under a deadline later is not.

### What is the single most useful thing to do first?

A data inventory: what personal data you hold, where it lives, who you share it with, and why. Every privacy regime assumes you can produce this, and most early teams cannot.

### Do I need to hire a privacy officer or buy a compliance tool?

At pre-seed to Series A, usually not. A named owner, a short checklist, and the ability to honor an access or deletion request are enough until you are actually in scope somewhere.

### Is this legal advice?

No. This is practical engineering and operations readiness from a fractional-CTO perspective. For whether a specific law applies to you and what it requires, talk to a privacy lawyer.
