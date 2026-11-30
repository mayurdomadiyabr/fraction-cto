---
title: OpenAI turned off Agent Builder and stored prompts today. Now what?
slug: openai-stored-prompts-agent-builder-shutdown
date: '2026-11-30T02:39:05.215Z'
category: Vendors
excerpt: >-
  OpenAI retires stored prompts, Agent Builder and Evals on November 30. What to
  fix today, and the dependency lesson behind it.
description: >-
  OpenAI shuts down /v1/prompts, Agent Builder and Evals on Nov 30, 2026. How to
  find affected code, migrate, and keep AI logic in your repo.
author: The founder of Fraction
readTime: 7
draft: false
---

If your AI feature started failing today, check this first. On November 30, 2026, OpenAI is shutting down three things it announced for retirement on June 3: the `/v1/prompts` endpoint and reusable prompt objects, Agent Builder, and the Evals dashboard, API and graders. The details are on OpenAI's [deprecations page](https://developers.openai.com/api/docs/deprecations).

The short answer: if your product fetched prompts from OpenAI by ID, built agents in Agent Builder, or ran quality checks through OpenAI Evals, that dependency is going away now. Move prompt text into your own code, rebuild agents on the Agents SDK, and move evals to a tool you control. The bigger lesson is that any vendor-hosted part of your AI stack, not just the model, is a dependency with an end date.

## What is shutting down, and the stated replacement

OpenAI lists each item with a replacement. Paraphrasing its table:

| Item | Status on the page | OpenAI's suggested path |
|---|---|---|
| `/v1/prompts` and reusable prompt objects | Deprecated, shutdown Nov 30, 2026 | Move prompt content into your application code |
| Agent Builder | Deprecated, shutdown Nov 30, 2026 | Agents SDK or ChatGPT Workspace Agents; ChatKit stays available |
| Evals dashboard, API and graders | Read-only, shutdown Nov 30, 2026 | Migrate to Promptfoo |

Two related dates are close behind. Self-serve fine-tuning job creation ends on December 15, 2026, and older models are on their own schedule, including GPT-4o and GPT-4.1, which we covered in [OpenAI's January model shutdown](/post-openai-gpt-4o-api-shutdown-january). Check the deprecations page for anything you call, because these dates are OpenAI's to change.

## Who is actually affected

Most startups with an AI feature will be fine. The ones caught out tend to fit one of three patterns.

### Prompts that live in the vendor dashboard

Stored prompts were convenient. A product person could edit the wording in a dashboard, and the app fetched the latest version by ID. No deploy needed. The cost of that convenience was that your product's behaviour lived in someone else's system, outside your version control, your code review and your rollback process.

If your code references a prompt ID rather than prompt text, it is affected.

### Agents built in a visual builder

Agent Builder let teams assemble multi-step agents without much code. That is a great way to prototype. It is a fragile way to run production, because the logic is not in your repository, and today it has to be rebuilt.

### Evals run on the vendor's platform

Teams that used OpenAI Evals for regression checks on prompts or models now need a new home for those test cases and graders. If those checks were part of your release process, that process has a gap until they are moved.

## What to do today if you are affected

Work in this order. The goal is to restore the product first and tidy up second.

1. **Find every reference.** Search your codebase and configuration for prompt IDs, the prompts endpoint, Agent Builder workflow IDs and Evals API calls. Do not forget background jobs, internal tools and scripts that run once a week.
2. **Recover the text.** If you still have the prompt wording somewhere, in a design doc, a ticket, a teammate's notes or logs of requests, copy it into your code now. OpenAI's page does not say whether stored prompts can be exported after shutdown, so do not assume they can.
3. **Inline the prompts.** Put the text in your repository, one file per prompt, with a version in the name or a comment. Load it at runtime. OpenAI's [migration guide for prompt objects](https://developers.openai.com/api/docs/guides/prompting/migrate-from-prompt-object) covers the mechanics.
4. **Rebuild agents in code.** Use the Agents SDK or the framework your team already knows. Start with the one workflow customers depend on most. OpenAI's [Agent Builder migration guide](https://developers.openai.com/api/docs/guides/agent-builder/migrate-from-agent-builder) is the place to start.
5. **Move evals.** Export your test cases if you still can, and rebuild them in a tool you control. OpenAI points to Promptfoo; any setup that keeps test cases in your repository and runs in your pipeline works.
6. **Ship behind a check.** Run a handful of real inputs through the new version and compare the outputs with what you saw before. Small wording drift in a prompt can change results.

For a product with three to five stored prompts and no agents, this is usually a day of work. For a product with several Agent Builder workflows and a real eval suite, plan on one to three weeks of a senior engineer's time. That is a rule of thumb, not a quote, and it depends heavily on how much of the logic was in the builder.

## The lesson: the model is not your only AI dependency

Founders usually think about AI vendor risk in terms of the model: price changes, quality changes, a model being retired. Today's shutdown is a reminder that the convenience layer around the model is a dependency too, often a less stable one.

Here is how we sort the pieces of an AI feature by who should own them.

### Own it in your repository

- **Prompts.** Plain text in version control, reviewed like code. You get history, rollbacks and a record of who changed what.
- **Orchestration logic.** The steps an agent takes, the tools it can call and the rules it follows.
- **Eval cases.** The inputs and expected behaviour that define "working" for your product. These are some of the most valuable assets an AI startup has, and they should never exist only in a vendor dashboard.

### Rent it, with an exit plan

- **The model itself.** Unless you have a very good reason, you rent this. Keep a thin layer between your code and the provider so a switch is days, not months.
- **Hosted tools** such as vector stores, file search or tracing. Fine to use, as long as you know how you would get your data out.

If this sounds like the debate about wrapping every vendor, it is a lighter version of it. You do not need a big abstraction layer, and building one has its own cost, as we argued in [wrapping your vendor to avoid lock-in](/post-vendor-abstraction-layer). You need your prompts, logic and tests to live with you.

## How to spot the next one before it bites

Every major AI provider retires features on a schedule, usually with several months of notice. The problem is rarely the notice. It is that nobody owns reading it.

- **Name an owner.** One engineer reads the deprecations pages of every AI vendor you use, once a month. Fifteen minutes.
- **Keep a dependency list** of AI features and endpoints, not just libraries. Which product feature uses which vendor capability. The general approach is in [making a dependency list in a day](/post-dependency-list-diligence).
- **Put dates on the calendar** the day a notice comes out, with the migration scheduled well before the deadline.
- **Prefer features with a code-first equivalent.** If a dashboard feature has no way to export what you build in it, treat it as a prototype tool.

This kind of hidden dependency is also what investors look for in diligence on AI products. A product whose core behaviour lives in a vendor console is a harder story to tell than one whose prompts and tests are in the repository.

## A short example

This is an illustrative composite. A seed-stage startup with an AI drafting feature stored four prompts in OpenAI so the founder could tweak wording without waiting on engineering. One engineer had used Agent Builder for an internal research assistant. Nobody tracked either as a dependency.

When the shutdown notice came out in June, a monthly vendor check would have caught it. Instead it was found in November, during a release review. The fix was a day and a half: four prompt files in the repository, a small admin page so the founder could still propose wording changes as pull requests, and a decision to retire the internal research assistant rather than rebuild it. The founder lost the instant-edit convenience and gained the ability to see exactly what changed when output quality shifted.

## FAQ

### Does this affect the Responses API or the models themselves?

Not by this shutdown. The items retired today are the prompts endpoint, Agent Builder and Evals. Models have separate retirement dates on the same deprecations page.

### Can we still use ChatKit?

OpenAI's deprecations page says ChatKit remains available. Check its docs for any changes to how it works without Agent Builder.

### Is it worth keeping prompts editable by non-engineers?

Yes, if it helps. Do it through your own system: a simple internal page that saves prompt changes as reviewed commits, or a config store you control, with history and rollback.

### What if we already missed the deadline?

Treat it as an incident. Restore the user-facing feature first with inlined prompts, tell affected customers if output changed, then do the tidier migration.

## What to do this week

Search your codebase for any reference to stored prompts, Agent Builder or the Evals API, and confirm the answer is none. Then write down every vendor-hosted AI feature your product depends on, with its owner. If that list is longer or vaguer than you expected, a [technical teardown](/teardown) maps these dependencies alongside the rest of your stack, our [pricing](/pricing) shows what that costs, and you can [book a call](/book-a-call) to talk it through.
