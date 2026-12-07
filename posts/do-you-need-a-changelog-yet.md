---
title: Do you need a public changelog yet?
slug: do-you-need-a-changelog-yet
date: '2026-12-07T04:34:18.040Z'
category: Knowing when
excerpt: >-
  When a public changelog starts paying off for an early startup, what a good
  entry looks like, and the mistakes that make one look stale.
description: >-
  When an early startup needs a public changelog, what to write in each entry,
  and the cheap habit to start before you have one.
author: The founder of Fraction
readTime: 5
draft: false
---

Short answer: you need a public changelog once customers start asking "what changed?" or "is this fixed yet?", which usually happens around your first ten to twenty paying customers. Before that, a short note in the email you already send is enough. What you need from the first release is an internal habit of writing down what shipped in plain language, because the public changelog is just that habit made visible.

This sounds like a small question, and in a sense it is. But I have watched teams get it wrong in both directions. Some spend a week building a polished release-notes site with three entries on it. Others ship every week for two years without telling anyone, and then wonder why customers think the product has stalled.

## What a changelog actually does

A changelog does four jobs, and each matters at a different stage.

**It shows momentum.** Prospects and existing customers both judge a young product partly by whether it is moving. A dated list of improvements answers "is this company alive and getting better?" without a sales call.

**It cuts support load.** When a customer asks whether a bug is fixed, a link to the entry is a complete answer. When behavior changes, a note before the change prevents a wave of confused tickets.

**It keeps your team honest about what shipped.** Writing one sentence per change in customer language forces the question "what does this do for a user?" A surprising amount of engineering work has no good answer, and that is useful to notice.

**It protects you when you change behavior.** If you remove a feature, change a limit or alter an API, a dated public note is how you show customers you told them. For anyone with integrations built on your product, it is the difference between a planned change and a broken workflow.

## The stages, and what each one needs

### Pre-launch and private beta

No public changelog. You ship many times a day, most changes are not interesting to anyone outside the team, and a public log would be noise. What you should do is keep a running internal list in whatever tool your team already uses. One line per meaningful change, in plain words. This becomes the raw material later.

### First paying customers

A short "what's new" section in your regular customer email, or a pinned post in a shared channel with design partners, is enough. Write it for the customer, not for the engineers: "You can now export reports to CSV" rather than "Added CSV serializer to report service".

### Ten to twenty customers and up

This is when a public page earns its place. The signs are concrete: customers ask what changed, sales wants something to point prospects at, and you start changing behavior that people depend on. A simple page on your site or in your help center is fine. Plenty of tools exist, but a markdown file rendered as a page works just as well at this size.

### Public API or integrations

Once customers write code against your product, the changelog stops being marketing and becomes a contract. Breaking changes need advance notice, a date, and a migration note. Look at how large API providers announce deprecations months ahead, and copy the discipline even if your timelines are shorter. This is closely tied to whether you should have a public API at all, and to the uptime commitments described in [your SLA promise vs your architecture](/post-sla-promise-vs-architecture).

## What a good entry looks like

Keep entries short, dated and written from the customer's side:

- **What changed**, in one sentence.
- **Who it affects**, if not everyone.
- **What they need to do**, if anything.

For example: "December 4. Reports now load up to three times faster for accounts with more than 10,000 records. No action needed." Or: "Starting January 15, the legacy export endpoint will stop accepting requests. Switch to the v2 endpoint; see the migration guide."

Group small fixes into one line rather than listing each. Nobody needs fourteen entries reading "fixed a bug". And never leave a security fix as a vague "improvements" note if customers need to act; tell them what to do.

## Mistakes I see

**Building the site before the habit.** A beautiful release-notes page with one entry from four months ago tells prospects the product stopped moving. A plain list updated every two weeks tells the opposite story.

**Engineer language.** Ticket numbers, internal service names and "refactored X" mean nothing to customers. If an entry only makes sense to the team, it belongs in the internal log.

**Announcing what has not shipped.** A changelog is a record, not a roadmap. Promising features there creates commitments you did not mean to make.

**No owner.** Like a status page, a changelog decays fast without one named owner. At a small company that is usually the founder or the product lead, not whichever engineer merged last. The same lesson came up in [do you need a public status page yet](/post-do-you-need-a-status-page-yet).

## Signs you need one now

- Customers regularly ask what changed or whether something is fixed.
- Your sales team has no way to show recent progress to prospects.
- You are about to change or remove behavior that customers rely on.
- Customers or partners build integrations against your product.
- Your monthly customer email has grown into a long list of shipped work.

If two or more are true, set up a simple page this month. If none are, keep the internal list and the email note.

## How this fits with leadership

A changelog nobody can fill in is a symptom. If the team cannot say in one plain sentence what shipped each week, the problem is usually not writing, it is that work is not tied to customer outcomes. That gap is one of the first things I look at in a [technical teardown](/teardown), and it is a common reason founders talk to me. If it sounds familiar, [book a call](/book-a-call).

## FAQ

### What is the difference between a changelog and release notes?

People use the terms loosely. Release notes usually describe one version in detail; a changelog is the running dated list of all changes. Early on, one page covering both is fine.

### How often should we update the changelog?

Every week or two is a good rhythm for an early product. Consistency matters more than volume.

### Should the changelog be public or behind login?

Public, unless it would reveal something sensitive. Prospects are one of the main audiences, and they are not logged in.

### Who should write the entries?

Engineers can draft them, but one owner, usually the founder or product lead, should edit them into customer language before they go out.

### Do we need a changelog tool?

No. A simple page or a markdown file published on your site is enough until you have many products or a public API with versioned releases.
