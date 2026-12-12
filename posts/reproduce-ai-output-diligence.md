---
title: Can you reproduce last month's AI output? Diligence asks
slug: reproduce-ai-output-diligence
date: '2026-12-12T02:46:38.628Z'
category: Fundraising
excerpt: >-
  Your model and prompts change constantly. If you cannot rebuild what the
  system did on a given day, diligence treats that as a control gap, not a
  detail.
description: >-
  Diligence asks how you version prompts and models so AI output is
  reproducible. What to track before a raise, and what the gap signals.
author: The founder of Fraction
readTime: 4
draft: false
---

Here is a question that catches careful teams off guard: "A customer complained about an answer your product gave on November 3rd. Can you show me exactly what the system did that day?"

For most early AI products the honest answer is no. The prompt has changed twice since, the model provider pushed a silent update, and the retrieval index is different. The output is gone and cannot be rebuilt. To an engineer that feels normal. To a diligence reviewer it reads as a missing control.

## Why reproducibility is a diligence question

Investors are not asking you to freeze your system. They are asking whether you can account for it. If a customer disputes an output, a regulator asks how a decision was made, or you need to debug a regression, you have to be able to answer "what did the system actually do, with which inputs." A product that cannot answer that has a blind spot where its audit trail should be.

The pieces that make an AI output reproducible are specific:

- The exact prompt, versioned, not the current one.
- The exact model and version, including the provider's point release where you can pin it.
- The retrieved context or data the model saw at that moment.
- The settings, such as temperature, that shaped the output.

Miss any one and you can only approximate what happened. Approximate is fine for a hobby project and not fine for something an investor is about to underwrite.

### What reviewers ask

The questions are plain and they compound:

- How do you version your prompts? Can you show me the prompt from a month ago?
- When your model provider updates a model, how do you know, and can you pin the old one?
- If a customer disputes an answer, how do you reconstruct what the system did?
- Who can change a prompt in production, and is that change logged?

That last one surprises people. Prompts are code. If anyone can edit the live prompt with no record, you have an unlogged path to change product behavior, which is a control gap on its own.

## What to put in place before the raise

You do not need heavy tooling. You need the prompt in version control, the model and its version recorded with every call, and a log that ties each output to the prompt version, model version, and inputs that produced it. Keep enough of that log to cover the window a customer or regulator might ask about.

A concrete example makes the standard clear. Say a support customer disputes an answer from three weeks ago. With versioning in place you look up the output log, find the prompt version and model version that were live that day, pull the context the model retrieved, and rerun it. Ten minutes, and you can show the customer exactly what happened and whether your later fix would now handle it. Without versioning, you are reconstructing from memory and hoping, and the customer can tell.

This overlaps with work you should be doing anyway. The same discipline that lets you reproduce an output is what lets your [eval set catch a regression when the model changes](/post-ai-eval-set-diligence). Versioning is the backbone both of them share.

If a model provider is about to retire a version you depend on, pinning and logging is also what tells you which parts of your product will change, and when. The alternative is finding out from a customer.

### What the gap signals

When a team cannot reproduce its own outputs, a reviewer does not assume malice. They assume the team is moving fast with no record of what it shipped, which means debugging is guesswork and accountability is thin. That is the kind of finding that does not kill a round but does shape the [technical risk the committee hears about](/post-diligence-red-flags), and shaping that narrative is better done by you than by a reviewer.

## How we handle it

When we take the technical lead into a raise, reproducibility is a checklist item we close early because it is cheap and it keeps paying off. Prompts into version control, model versions logged, an output log that ties it together. A day of work, and the diligence answer goes from "we cannot rebuild that" to "here it is."

If you are raising on an AI product and you have never tried to reconstruct a past output, try it this week. If you cannot, that is worth fixing before an investor asks. You can [book a call](/book-a-call) and we will help you close the gap quietly, before it is a question on a call.

## FAQ

### We use a hosted model we cannot pin. What then?
Record the model name and version string the provider returns with each call, and log the provider's change announcements. You may not be able to run the old version forever, but you can at least show what version produced a given output and when it changed.

### How long should we keep output logs?
Long enough to cover the disputes and questions you can reasonably expect, which usually means several months at minimum. If you operate in a regulated space, the retention requirement there sets the floor.

### Is this only about compliance?
No. The same records that satisfy a reviewer are what let you debug a bad output, prove a fix worked, and defend a decision to a customer. Compliance is the reason it comes up in diligence, but the day-to-day value is debugging.

### Does temperature really matter for reproducibility?
If you run with any randomness, identical inputs can give different outputs, so you cannot reproduce a specific response exactly. You can still reproduce the conditions. For anything where the exact output matters, many teams run that path at a fixed setting for this reason.
