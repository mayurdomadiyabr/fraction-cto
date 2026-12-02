---
title: 'Fine-tune, RAG, or a better prompt? OpenAI just forced the choice'
slug: fine-tune-rag-or-better-prompt
date: '2026-12-02T03:00:57.944Z'
category: Decisions
excerpt: >-
  OpenAI ends self-serve fine-tuning jobs on December 15. Most teams never
  needed it. Work prompt, then retrieval, then fine-tune.
description: >-
  OpenAI stops new self-serve fine-tuning jobs on Dec 15, 2026. When to fix the
  prompt, add RAG, or fine-tune, and what to keep if you already did.
author: The founder of Fraction
readTime: 6
draft: false
---

If your team was planning to fine-tune a model "next quarter", the plan just got a deadline. OpenAI's [deprecations page](https://developers.openai.com/api/docs/deprecations) says that from December 15, 2026, no organization can create new self-serve fine-tuning jobs. It had first said January 6, 2027, then moved the date up. Models you already fine-tuned keep serving until OpenAI retires the base model underneath them.

The short answer for most founders: you probably did not need fine-tuning. Work the problem in this order. Fix the prompt and add examples first. Add retrieval (RAG) when the model is missing facts. Reach for fine-tuning only when you have a measured gap that the first two cannot close, a few hundred clean examples, and a way to keep the result running when the vendor moves.

## Why this decision keeps getting made backwards

In the room, fine-tuning usually comes up for the wrong reason. A founder sees the AI feature give a wrong or off-brand answer, and someone on the team says "we should train it on our data". It sounds like ownership. It sounds like a moat. It is often the most expensive way to fix a problem that a better prompt fixes in an afternoon.

The three tools solve different problems, and mixing them up is where the money goes.

- **Prompting** changes what you ask. It is instant, free to change, and versioned in your code.
- **Retrieval** changes what the model knows at the moment it answers. You look up the relevant documents and put them in the prompt.
- **Fine-tuning** changes how the model behaves by default: its format, tone, and habits on a narrow task.

Microsoft's own guidance on [when to fine-tune](https://learn.microsoft.com/en-us/azure/ai-services/openai/concepts/fine-tuning-considerations) says the same thing in vendor language: build a baseline with prompting and RAG first, and start with RAG if you need to add knowledge. Fine-tuning does not reliably teach a model new facts. It teaches it patterns.

## The order to work in

### Step 1: a better prompt, with examples

Before anything else, write down ten to twenty real inputs where the feature fails, and what a good answer looks like for each. That list is the start of an eval set, which we cover in [how to test an AI feature](/post-ai-feature-evals).

Then fix the prompt against that list. The fixes that work most often are boring:

- State the output format exactly, with one complete example.
- Add three to five worked examples of hard cases inside the prompt.
- Tell the model what to do when it does not know, instead of hoping it will say so.
- Split one giant prompt into two smaller steps when it is doing two jobs.

Rule of thumb from engagements: a team that has never run a structured prompt pass gets most of its "we need fine-tuning" complaints closed in one to three days of this work. If you have not done it, you are not ready to judge fine-tuning.

### Step 2: retrieval, when the problem is missing facts

If the model gives fluent answers that are wrong about your product, your pricing, or your customer's account, that is a knowledge problem. Fine-tuning will not fix it well, and it will go stale the day your docs change.

Retrieval fixes it. You store your documents, look up the few passages that match the question, and pass them in with the prompt. It updates the moment you update a document, and you can show the user where an answer came from. For most early teams Postgres with a vector extension is enough to start, which we argued in [do you need a vector database yet](/post-do-you-need-a-vector-database-yet).

### Step 3: fine-tuning, when the gap is behaviour and you can prove it

Fine-tuning earns its place in a small set of cases:

- A narrow, high-volume task where a smaller fine-tuned model can match a larger general one, and the per-call saving is real at your volume.
- A strict output style or structure that the model keeps drifting from even with good examples.
- Instructions so long that they crowd the prompt and slow every call.

Notice what all three have in common. You can only know you are in one of them if you already have an eval set and numbers from steps 1 and 2. "It feels off-brand" is not a measured gap.

## What the OpenAI change means if you already fine-tuned

If you have a fine-tuned OpenAI model in production, nothing breaks on December 15. You can keep calling it. What ends is your ability to create a new self-serve training job. That has three practical effects.

### You cannot retrain

If your fine-tuned model was meant to be refreshed every quarter with new examples, that loop stops. Each refresh after the cutoff has to happen somewhere else.

### The base model still has a retirement date

Fine-tuned models follow the shutdown schedule of the base model they were built on, per the same OpenAI page. When that base model is retired, your fine-tune goes with it. We wrote about planning for that in [when your AI model gets deprecated](/post-ai-model-deprecation-risk).

### Your training data is the asset, not the model

Make sure you hold a clean copy of the training file, the eval set, and the exact prompt format the model expects. Those move to another provider or an open-weight model. The trained weights on OpenAI do not.

If you need to train before the cutoff, check first whether your organization still qualifies. The page says organizations that never ran a fine-tuning job lost access on May 7, 2026, and those with no fine-tuned inference in the previous 60 days lost it on July 2. A last-minute job is worth it only if you already have the data and the evals ready. Do not rush a fine-tune to beat a deadline when you have never proven you need one.

## A worked example

This is an illustrative composite of a pattern we see, not one client.

A seed-stage B2B startup had an AI feature that drafted replies to support tickets. The founders wanted to fine-tune on two years of past tickets so the drafts "sound like us".

We pulled 40 tickets where drafts had been rejected and sorted the failures:

| Failure | Share of the 40 | Real cause | Fix |
|---|---|---|---|
| Wrong facts about plans or limits | about half | Model did not know current pricing | Retrieval over the help center |
| Too long, wrong tone | about a third | Prompt never said how long or how formal | Prompt with three example replies |
| Invented a feature | a handful | No "say you are not sure" instruction | One line in the prompt |

Not one failure needed fine-tuning. Two weeks of prompt and retrieval work moved the acceptance rate on that same set of 40 from under half to most of them. The fine-tune would have trained the model on two years of replies that quoted old prices.

## How to decide this week

1. Write the eval set: 20 to 50 real cases with good answers.
2. Run a focused prompt pass and score it.
3. If failures are about facts, add retrieval and score again.
4. Only if a clear behaviour gap remains, price fine-tuning against what it saves, including where you will train it next year.

If your team is pushing fine-tuning and you cannot tell whether it is the right call, that is the kind of decision we pressure-test in a [technical teardown](/teardown). You can also [book a call](/book-a-call) and walk through your eval numbers with us.

## FAQ

### Does fine-tuning teach the model our company's knowledge?

Not reliably. Fine-tuning mostly shapes format, tone and habits. For facts that change, such as pricing, docs or account data, retrieval works better and stays current.

### Will our existing fine-tuned OpenAI model stop working on December 15?

No. According to OpenAI's deprecations page, you can keep running inference on it until its underlying base model is retired. What stops is creating new self-serve training jobs.

### Is fine-tuning ever worth it for an early-stage startup?

Sometimes, for a narrow high-volume task or a strict output style, once you have an eval set showing prompting and retrieval fall short. Without those numbers it is usually premature.

### What should we keep if we move providers later?

Your training examples, your eval set and your prompt format. Those transfer. Vendor-hosted weights do not.
