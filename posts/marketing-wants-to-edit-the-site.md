---
title: 'Marketing wants to edit the site. Build a CMS, buy one, or neither?'
slug: marketing-wants-to-edit-the-site
date: '2026-12-09T03:27:13.630Z'
category: Decisions
excerpt: >-
  The request looks small. Underneath it sits a two-year decision about who owns
  your marketing site and how much of an engineer goes to copy edits.
description: >-
  Marketing wants to edit the site without you. When to buy a headless CMS, when
  a Git workflow is enough, and when to just wait.
author: The founder of Fraction
readTime: 6
draft: false
---

The request arrives in a Slack message. "Can we get a way to edit the homepage copy ourselves? Waiting on engineering for every word change is slowing us down." It sounds like a small ask. Underneath it is a decision about who owns your marketing site for the next two years, and how much of your engineer's week goes to copy changes.

Here is the short answer. If the people asking will edit a handful of pages a few times a month, do not buy a content platform yet - put the content in a structured file and give them a safe way to change it. If they will edit often, across many page types, and they are non-technical, a hosted CMS earns its keep. If the "site" is really your product UI, a CMS is the wrong tool and you want a different conversation.

## What the request is actually about

Three different problems hide inside "let us edit the site," and they have different answers.

The first is a bottleneck problem. Every copy tweak goes through an engineer, sits in a queue, and ships on the next deploy. The cost is not the five minutes of work. It is the context switch and the wait. If your engineer fields two or three copy changes a week, that is real money and real annoyance, and it is the clearest case for handing editing away.

The second is a structure problem. Marketing wants to spin up new landing pages, case studies, or blog posts without a developer each time. That is a content-model question, not a text-box question. It is the strongest reason to reach for a proper CMS, because the value is in repeatable templates, not one-off edits.

The third is a control problem in disguise. Sometimes the real ask is "we want to move fast and we do not trust the current process." A tool will not fix that. A clear publishing workflow will.

Name which one you have before you shop for software. The framing I use when I [tear down motion versus progress](/teardown) applies here too: the loudest symptom is rarely the thing worth paying to fix.

## The three real options

### Option one: keep it in the repo, add a safe edit path

For a small marketing site, the cheapest honest answer is to keep content in your codebase as structured files (Markdown or similar) and give non-engineers a controlled way to change them. A Git-based editor, or even a well-labeled pull-request flow, lets marketing propose changes that an engineer approves in seconds. You pay nothing new, your content stays versioned, and every change is reviewable.

This is the right call when the number of editable pages is small, changes are occasional, and the people editing can tolerate a review step. It stops being the right call the moment the review step becomes the new bottleneck.

### Option two: buy a hosted headless CMS

A headless CMS stores your content and serves it through an API, while your site stays yours. The win is that non-technical people get a real editing interface, you define content types once, and marketing can produce new pages from templates without touching code.

Expect to pay for it as you grow. Free and starter tiers exist and are genuinely useful early, but the honest planning number is this: per-seat plans climb with your team and usage plans climb with your traffic, and a free tier can turn into a few hundred dollars a month once you add locales, content types, or seats. One widely cited trap is a CMS that costs nothing at launch and roughly 300 dollars a month a year later. That is not a reason to avoid it. It is a reason to read the pricing page past the first column before you commit.

Buy this when you have many page types, frequent edits, and non-technical editors who need to work without you. The decision mirrors other [build-or-buy calls like the internal admin panel](/post-build-or-buy-internal-admin): the question is never "can we build it," it is "is this the thing we should spend our building on."

### Option three: wait

If marketing is asking for something they will use twice a quarter, you do not have a CMS problem. You have a two-hour problem. Make the two or three pages they care about editable, write down the process, and revisit in a quarter. Waiting is a real option, and it is usually the right one before you have a repeatable content operation.

## When a CMS is the wrong tool entirely

If the editable thing is inside your product - pricing shown to customers, feature descriptions rendered in the app, in-product help - a marketing CMS is a poor fit, and you are really asking about in-app configuration. That is closer to a [design-system and component question](/post-do-you-need-a-design-system-yet) than a content platform, and bolting a marketing CMS onto your product UI tends to age badly. Keep the two separate.

## How I decide in the room

I ask four questions. How many distinct page types need editing. How often do they change. Can the editors tolerate a review step. Is this the marketing site or the product. Many page types, frequent changes, non-technical editors, marketing site: buy the CMS. Few pages, occasional changes, a tolerable review step: keep it in the repo. Product UI: different conversation. Unsure and low volume: wait a quarter and watch.

The mistake I see most is skipping straight to the tool comparison. Teams spend a week comparing vendors for a problem that was two editable pages and a written process. The opposite mistake is making an engineer the permanent copy desk because nobody wanted to spend a day on it.

## FAQ

### Is a free CMS tier enough for a seed-stage startup?

Often yes, early. Free and starter tiers cover a small marketing site well. Just plan for the step up: seats and traffic both push you into paid tiers, and the jump can be several hundred dollars a month. Budget for the tier you will be on in a year, not the one you start on.

### Should we build our own CMS?

Almost never. A custom CMS is a product in itself, with editing UI, versioning, media handling, and permissions to maintain forever. Unless content management is your actual business, that engineering time is better spent on your product.

### What is the difference between a headless CMS and a page builder?

A page builder gives a visual, drag-and-drop editing surface and suits simple marketing pages. A headless CMS stores structured content and serves it by API, which suits many templated page types and multiple channels. Visual editors feel faster at first and get in the way once your content is structured.

### How do I stop a CMS from hurting SEO or page speed?

Serve content statically or cached where you can, keep the rendered output under your control, and avoid shipping the editing tool to visitors. A CMS should change who edits content, not how fast the page loads.

If you are weighing this and are not sure which of the three problems you actually have, that is exactly the kind of call worth a second opinion before you sign anything. [Book a call](/book-a-call) and we will sort it in half an hour.
