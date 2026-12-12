---
title: Diligence asks to see your AI eval set. Have one.
slug: ai-eval-set-diligence
date: '2026-12-12T02:46:38.141Z'
category: Fundraising
excerpt: >-
  Investors used to ask if your product worked. Now they ask how you know it
  works. The answer is an eval set, and most founders do not have one ready.
description: >-
  Technical diligence now asks for your AI eval set and regression tests. What
  to build before the raise, and what a thin answer signals.
author: The founder of Fraction
readTime: 4
draft: false
---

A year ago, a diligence call on an AI product ended when the demo worked. Now the demo is the easy part. The question that stalls the call is quieter: "How do you know it still works after you change the prompt?"

If the honest answer is "we try a few examples and eyeball it," you have a problem that is cheap to fix now and expensive to fix under a term-sheet deadline.

## What an eval set actually is

An eval set is a fixed collection of inputs with known-good outputs that you run your AI feature against on every change. It is the AI equivalent of a test suite. When you tweak a prompt, swap a model, or change retrieval, you run the eval set and see whether quality went up, held, or quietly dropped.

Most early teams skip this because the feature "feels right" in the demo. That works until the day a model provider ships a new version, your prompt behaves differently, and a customer notices before you do. I have watched a founder lose two days to a silent quality regression that an eval set would have caught in ten minutes.

For diligence, the eval set does two jobs. It proves the feature has a measurable quality bar. And it proves you can change the system without breaking it, which is the thing an investor is really buying.

### What investors ask for, specifically

The questions are concrete and they are getting sharper. Expect some version of these:

- Do you have a held-out eval set, and how big is it?
- What metric do you track, and what is the current number?
- When you last changed the model or prompt, what did the eval show before and after?
- How do you catch a regression before a customer does?

A reviewer is not looking for a perfect score. A feature that is right 82 percent of the time with a clear measurement beats one that claims 97 percent in a live demo with no way to reproduce it. The measured number is the asset. The demo number is a story.

## What to build before you raise

You do not need an evaluation platform. You need a file and a habit.

Start with 30 to 50 real examples pulled from actual usage, each with the output you would accept. Cover the common cases and the three or four failure modes you already know about. Store it in the repo next to the code it tests, not in someone's notebook. Write one script that runs the feature over the set and prints a score. Run it on every change to the AI path.

That is enough to change the diligence conversation. You can say: here is the set, here is the current number, here is the number from last month, and here is the commit where it moved. That answer does more for your valuation than another slide.

If you have shipped an AI feature but never measured it this way, the groundwork is the same work described in [how to tell whether an AI feature is actually good](/post-ai-feature-evals). The difference is that diligence makes it urgent and makes it visible.

### What a thin answer signals

When a team cannot produce an eval set, a careful reviewer does not conclude the product is bad. They conclude that the team cannot tell good from bad on its own, which means every future change is a gamble. That reads as risk, and risk changes the price. It is one of the [quieter technical red flags that move a round](/post-diligence-red-flags), because it is invisible in the demo and obvious the moment someone asks a second question.

The reps and warranties you sign at the close assume your product performs as described. An eval set is how you know that is true before you put your name to it.

## How we handle it

When we run point on the technical side of a raise, the eval set is one of the first things we check and, if it is missing, one of the first things we build. It is usually a day or two of work and it pays for itself in the first diligence call. We would rather hand a reviewer a measured 80 than defend an unmeasured 97.

If you are heading into a raise on an AI product and you are not sure your quality is measurable, that is worth a conversation before the first investor call, not after. You can [book a call](/book-a-call) and we will tell you honestly whether your evals would survive a sharp reviewer.

## FAQ

### How many examples does an eval set need?
Enough to be representative, not exhaustive. Thirty to fifty real cases that cover your common inputs and known failure modes is a credible start for a seed-stage product. You add to it every time a new failure shows up in production.

### Can we build the eval set during diligence?
You can, but it reads as reactive, and you will be building it under time pressure while answering twenty other questions. Building it beforehand turns a defensive answer into a confident one. The work is the same either way; only the timing changes.

### What metric should we track?
Whatever matches what the feature is supposed to do: exact-match accuracy for structured output, a pass or fail judgment for open-ended responses, a human-graded score for quality. One clear number you trust beats three you cannot explain.

### Does this apply at pre-seed, or only Series A?
It scales with how central AI is to the product. If the AI feature is the product, expect the question at pre-seed. If it is a minor convenience layer, a lighter answer holds at seed and the full treatment matters by Series A.
