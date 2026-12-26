---
title: 'Pre-seed diligence is mostly about you, not your code'
slug: pre-seed-technical-diligence
date: '2026-12-26T02:47:03.671Z'
category: Fundraising
excerpt: >-
  At pre-seed there is barely any code to inspect, so investors diligence the
  founder and the plan instead. Here is what actually gets checked and how to be
  ready for it.
description: >-
  At pre-seed there is barely any code to inspect. Here is what investors
  actually check about you and your plan, and how to be ready.
author: The founder of Fraction
readTime: 5
draft: false
---

At pre-seed, technical diligence rarely means someone reading your repository. There usually is not enough code to read, and the check is often a convertible note or a SAFE that does not warrant a deep review. So investors diligence the two things that do exist: the founder's judgment and the plausibility of the plan. Founders who prepare for a code review and get asked about decisions instead come across unready.

I have sat on both sides of these calls. The pre-seed version is short, conversational, and more revealing than founders expect. Here is what is actually being checked.

## What a pre-seed investor is really testing

The money is a bet on a person before it is a bet on a product. The technical portion of diligence at this stage is designed to answer three quiet questions.

### Can this founder make technical decisions without being conned?

Most pre-seed founders are not engineers, and investors know it. What they are checking is whether you can reason about technical tradeoffs and whether you know what you do not know. A founder who says "I do not know the right database, so here is how I would find someone to decide" scores better than one who confidently repeats a buzzword they cannot define. The failure mode investors fear is a non-technical founder who will be led by whoever speaks last, especially an agency. That specific risk is why I wrote [the senior team that pitched you is not the team building your product](/post-agency-pitch-team-vs-delivery-team).

### Is the build plan proportional to the raise?

If you are raising 500k and your plan requires a team of eight and eighteen months to reach a first demo, the plan and the raise disagree. Investors are checking whether you have sized the work honestly. A good pre-seed plan reaches a specific, testable milestone on the money raised, with enough margin to be wrong once.

### Is there a reason the first version will exist at all?

Whether that is a technical co-founder, a fractional lead, a contractor you have worked with, or you shipping it yourself. Investors are not requiring a CTO at pre-seed. They are requiring a credible answer to "who builds this, and why do you believe they can."

## What does not matter yet

Equal parts of pre-seed prep get wasted on things that do not move the decision.

- You do not need SOC 2. You almost certainly do not need it for two more stages. I laid out when it does matter in [do you need SOC 2 to raise](/post-soc2-to-raise).
- You do not need a scalability plan for 10x users. You need something that works for your first fifty. Premature scaling is a negative signal at this stage, not a positive one.
- You do not need a polished architecture diagram. You need to be able to describe, in plain language, what the system does and the one or two decisions that are load-bearing.
- You do not need test coverage numbers, a CI pipeline story, or an incident runbook. Those become real at seed and Series A, not before.

Spending your prep time here makes you look like you are optimizing for the wrong stage, which is itself a judgment signal.

## How to prepare for the call

The preparation is mostly about being able to think out loud, not about producing documents.

Be ready to walk through your one or two real technical decisions and the alternatives you rejected. "We are starting with a no-code tool because the first job is learning whether anyone wants this, and I can rebuild once I know" is a strong answer. It shows you are spending the raise on learning, not on engineering vanity.

Be honest about what is held together with tape. Pre-seed investors expect a prototype to be fragile. What they do not forgive is a founder who claims the prototype is production-grade when a two-minute conversation reveals it is not. Overclaiming at pre-seed poisons the trust you will need at seed, when diligence actually gets teeth. The jump in scrutiny between these stages is real, and I mapped it in [how deep diligence goes at seed versus Series A](/post-diligence-depth-seed-series-a).

Have a clear answer for the build question. If it is a fractional CTO, say so and be able to explain the arrangement. If it is a contractor, know what happens to the code and the relationship if you raise a larger round. If it is you, be honest about your own ceiling and when you will need to hand off.

Finally, keep the plan and the raise in the same sentence. "This 600k gets us to a working product and ten paying design partners in nine months, and here is roughly how the money splits" is the whole technical diligence at pre-seed, compressed. If you can say that and defend it, you will pass.

## FAQ

### Do investors look at your code at pre-seed?
Rarely, and rarely in depth. There is usually too little code to matter and the instrument does not justify a deep review. The check is about your judgment and plan, not your repository. That changes at seed and especially Series A.

### Do I need a technical co-founder to raise pre-seed?
No, but you need a credible answer for who builds the product. That can be a co-founder, a fractional CTO, a trusted contractor, or you. What loses rounds is having no answer or an answer that falls apart under one follow-up question.

### What is the fastest way to fail pre-seed technical diligence?
Overclaiming. Saying the prototype is more real than it is, naming technologies you cannot reason about, or presenting a plan that needs far more money or time than you are raising. Each one tells the investor you cannot be trusted to steward the capital.

If you are heading into a pre-seed raise and want a technical partner who can sit in those calls or prep you for them, that is exactly the kind of thing [a fractional CTO engagement](/pricing) is for. [Book a call](/book-a-call) and we can talk through your specific raise.
