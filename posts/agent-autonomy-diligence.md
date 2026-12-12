---
title: Diligence will test whether your agent is really autonomous
slug: agent-autonomy-diligence
date: '2026-12-12T02:46:38.384Z'
category: Fundraising
excerpt: >-
  Calling a workflow an agent is easy. Proving it runs without a human in the
  loop is not. Reviewers now measure the gap, and the gap changes your
  valuation.
description: >-
  Investors test agent claims against real behavior. What share of work your
  agent completes alone, and why agent washing gets caught in diligence.
author: The founder of Fraction
readTime: 4
draft: false
---

There is a question going around diligence calls that sounds friendly and is not: "Walk me through one task your agent did end to end, with nobody touching it."

If the honest demo involves a person approving a step, editing an output, or quietly rerunning the thing when it fails, you do not have an autonomous agent. You have a workflow with a human in it. That can be a fine product. It is not the product your deck probably describes, and the gap between the two is now something reviewers measure.

## Why this question exists now

Enough companies have labeled a scripted chatbot or a single prompt as an "agent" that reviewers have a name for it. The polite version is agent washing. The check is simple and hard to fake: what share of real tasks does the system complete without a human, which steps still need a person, and what does that human review cost.

The reason it matters for price is that autonomy is the whole valuation story. A tool that drafts something for a person to finish scales with how many people you sell to. An agent that finishes the work itself scales differently, and investors pay for the second thing. So they check which one you actually built.

### What they actually measure

Expect reviewers to push past the demo and ask for numbers:

- Of the last 100 tasks, how many finished with no human intervention?
- Which steps still require a person, and why?
- When the agent is unsure, what happens? Does it stop, guess, or escalate?
- What does one human review cost in time and money, and how does that scale?

These are not trick questions. They are the questions you should already be asking yourself. If you cannot answer them, that absence is the finding.

## The honest version wins

The instinct is to oversell the autonomy. Resist it. A reviewer who catches one inflated claim re-reads every other claim with suspicion, and now you are defending the whole deck instead of one number.

The stronger move is to own the boundary. "The agent completes 70 percent of tasks unattended. The other 30 percent escalate to a human because they involve an edge case we have not automated yet. Here is the plan to move that line." That answer shows you understand your own system, which is exactly what the question is testing. A measured 70 percent beats a claimed 100 percent that falls apart on the second example.

This is the same trap as a [demo that works beautifully but cannot survive a second question](/post-ai-agent-demo-to-production). The demo is built to impress. Diligence is built to find the seam.

### The quiet risk: actions nobody reviews

There is a second edge to the autonomy question, and it points the other way. If your agent truly acts on its own, a reviewer will ask who watches what it does. An agent that moves money, sends email, or changes customer data without a log and a human check is not a maturity signal. It is a liability, and it connects to the broader problem of [agent actions that nobody reviews](/post-ai-agent-actions-nobody-reviews).

So the target is not maximum autonomy. It is honest autonomy with the right controls around it. Reviewers can tell the difference, and they reward the team that clearly can too.

## How we prepare founders for it

When we help a founder get ready for a raise on an agent product, we run the measurement before the investor does. We take the last few hundred real tasks, count the ones that finished clean, and write down where the humans actually are. Usually the real number is lower than the pitch, and knowing that early is a gift. You get to decide how to frame it instead of getting caught by it.

A useful exercise before the call: take one week of real tasks and sort them into three buckets. Finished clean with no human. Finished but a human edited the output. Failed or escalated. The ratio between those three buckets is the number investors are after, and seeing it on paper usually reframes how the founder talks about the product. It also tells you where to spend engineering next, because the second bucket, the near-misses a human quietly fixed, is where the cheapest autonomy gains hide.

If your product is sold as an agent and you have never counted the unattended completion rate, that is worth doing before the first partner meeting. You can [book a call](/book-a-call) and we will help you find the real number and the story that goes with it.

## FAQ

### Is it bad to have a human in the loop?
No. Many good products keep a human in the loop on purpose, for safety or quality. The problem is only calling that fully autonomous when it is not. Describe what you built accurately and the human step becomes a design choice, not a weakness.

### What completion rate is good enough to raise on?
There is no single bar. What matters is that the number is real, trending up, and paired with a credible plan to raise it. A believable 65 percent with momentum beats a suspicious 99 percent.

### How do investors actually verify the claim?
Usually by asking for recent task logs, watching a few real runs rather than the set demo, and sometimes talking to a customer about how much manual work is still involved. The easiest way to pass is to have run the same check yourself.

### We are pre-seed with no real usage yet. What then?
Then be honest that the autonomy is a target, not a measured fact, and show the prototype evidence you do have. Reviewers are far more forgiving of an early product described plainly than a thin one described as finished.
