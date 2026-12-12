---
title: Gartner says 40% of agent projects die by 2027. Be in the 60%
slug: greenlight-agent-project-2027
date: '2026-12-12T02:50:02.539Z'
category: Decisions
excerpt: >-
  Gartner expects over 40 percent of agentic AI projects to be canceled by the
  end of 2027. If you are penciling an agent into next year's plan, here is how
  to not be one of them.
description: >-
  Gartner says 40%+ of agentic AI projects will be canceled by 2027. A founder's
  checklist to greenlight an agent project that survives.
author: The founder of Fraction
readTime: 6
draft: false
---

If you are writing your 2027 plan and an AI agent is on it, start with the number that should shape the decision: Gartner expects more than 40 percent of agentic AI projects to be canceled by the end of 2027. The reasons it gives are not mysterious. Escalating costs, unclear business value, and inadequate risk controls. Every one of those is something you can check before you commit, not after you have spent two quarters and a chunk of runway.

This is not a reason to avoid agents. It is a reason to greenlight the right one, on purpose, with the failure modes named in advance.

## Why so many agent projects get canceled

Gartner's own framing is blunt: most agent projects right now are early experiments driven by hype and often misapplied, which hides the real cost and complexity of running them at scale. That matches what I see in founder conversations. The project does not fail because the technology cannot work. It fails because nobody wrote down what "working" had to mean, and the bill arrived before the value did.

Three patterns do most of the damage.

### Cost that only shows up at scale

An agent that costs a few cents per run in a demo can cost real money across thousands of real users, because a single user request can fan out into many model calls behind the scenes. I have watched a prototype that looked cheap turn into a line item nobody had modeled, because each task quietly made a dozen calls instead of one. The demo hides this. The invoice does not.

Before you commit, model the cost per task at your expected volume, not your demo volume, and ask what happens if usage doubles. If the honest answer is "we have not looked," that is the first thing to fix. This is the same discipline as watching [which customers cost you more than they pay](/post-per-customer-ai-margin-diligence): the blended number lies, the per-task number tells the truth.

### Value nobody defined

"We will build an agent" is a technology decision wearing the costume of a business decision. The question that actually matters is which specific, measurable job the agent does better, cheaper, or faster than what you do today. If you cannot name the job and the number attached to it, you are funding an experiment and calling it a product.

A useful test: write the one sentence that says what changes if the agent works. "Support resolves 30 percent of tickets with no human, cutting response time in half." That sentence is a target you can hold the project to. "We will have an AI agent" is not.

### Risk controls bolted on too late

The third Gartner reason is inadequate risk controls, and it is the one founders discount until it bites. An agent that can take actions in the real world, send email, move money, change customer data, needs a boundary and a log from day one. Retrofitting that after launch is expensive and, in the meantime, you are exposed. The question "what is the worst thing this agent can do unsupervised, and what stops it" belongs in the plan, not the postmortem.

## The greenlight checklist

Here is the short version I walk founders through before they commit a quarter to an agent. If you cannot answer four of these five with something concrete, the project is not ready to greenlight yet.

- What one measurable job does this agent do, and what is the target number?
- What does one task cost at real volume, and what happens if volume doubles?
- What can the agent do unsupervised, and what is the hard stop if it goes wrong?
- How will you know it is working, as a number you track, not a feeling?
- If it is not working in 90 days, what is the kill signal, and who calls it?

That last question is the one most plans skip, and skipping it is how a project becomes a zombie: not succeeding, not dead, just quietly eating budget. Deciding the kill signal up front is not pessimism. It is what lets you take the bet at all, because you know the downside is bounded. The same logic applies to [the project you should abandon rather than finish](/post-sunk-cost-abandon-project), except here you get to set the exit before you start.

### Build or buy is part of the decision

Gartner also flagged "agent washing," where vendors relabel a chatbot or a workflow tool as agentic, and estimated that of the thousands of vendors claiming agentic features, only around 130 genuinely deliver them. That is relevant to your plan in two directions. If you are buying, it means the label on a vendor's product tells you almost nothing, and you have to test the real autonomy yourself. If you are building, it is a reminder that calling your own internal tool an agent does not make it one.

Most early-stage founders should not build the hard part from scratch. Deciding which half to build and which to buy is its own decision, and getting it wrong is a common way the cost spirals. It is worth thinking through [whether you are building the wrong half of your agent](/post-build-or-buy-ai-agent) before you write a line of code.

## What this means for your 2027 plan

The headline number is a warning, not a verdict. Gartner also expects that by 2028 at least 15 percent of day-to-day work decisions will be made autonomously through agents, up from none in 2024. The technology is real and the direction is clear. The 40 percent that get canceled are not the ones that bet on agents. They are the ones that bet without naming the job, the cost, and the stop.

So put the agent in the plan if it earns its place. Attach the one-sentence job. Model the cost at real volume. Name the boundary and the kill signal. Do that, and you are not gambling on a trend. You are making a decision you can defend to yourself, your team, and, when the time comes, your board.

If an agent is on your 2027 roadmap and you want a second set of eyes on whether it survives contact with real cost and real risk, that is exactly the kind of call we take. You can [book a call](/book-a-call) and we will pressure-test the plan before you commit the quarter to it.

## FAQ

### Does the Gartner number mean we should not build an agent?
No. It means roughly four in ten projects get canceled for avoidable reasons: cost, undefined value, and weak controls. The point is to clear those three before you commit, so you are building in the surviving 60 percent rather than discovering the problems halfway through.

### How do I estimate agent cost before building?
Take one realistic task, count how many model calls it actually triggers end to end, multiply by your expected task volume, then double it to stress-test. Demo-volume math is the trap. The cost that kills projects shows up only at real scale.

### What is "agent washing" and why does it matter to a founder?
It is relabeling a chatbot, assistant, or automation tool as an agent without real autonomy. It matters because a vendor's "agentic" label tells you little, so you have to test how much work the thing actually completes on its own before you buy or benchmark against it.

### We already started an agent project. How do we tell if it is in the 40%?
Check it against the greenlight list: is the job defined, is the cost modeled at real volume, are there controls and a kill signal. If it is already live and misbehaving, that is a different decision, closer to whether you [pull the agent back or fix it in place](/post-pull-ai-agent-back).

### What is a reasonable timeframe to judge an agent project?
Set a checkpoint around 90 days with a specific number attached. Long enough to learn something real, short enough that a failing project does not quietly consume two quarters before anyone calls it.
