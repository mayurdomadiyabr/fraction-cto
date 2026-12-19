---
title: Diligence asks who can ship to production. Can you answer?
slug: who-can-ship-to-production-diligence
date: '2026-12-19T05:40:29.427Z'
category: Fundraising
excerpt: >-
  At most early startups, anyone with repo access can push to production, and
  reviewers read that as a control gap you can close in an afternoon.
description: >-
  Diligence asks who can deploy to production and whether it is controlled. What
  reviewers look for, and how to close an open setup before you raise.
author: The founder of Fraction
readTime: 5
draft: false
---

Here is a question most founders freeze on in a diligence call: who can ship code to production right now, and what stops them from shipping something bad? If the honest answer is "anyone with repo access, and nothing," you have a control gap. The good news is that it is one of the cheapest gaps to close before a raise, and reviewers care more about seeing a deliberate setup than a heavyweight one.

I sit in these calls as a fractional CTO, often on the founder's side of the table. The deploy question comes up early because it is a fast read on how a team actually operates, not how a deck says it does. This is what reviewers are listening for, and what to put in place this week.

## Why diligence asks about deploys at all

A deploy is the moment your code becomes your customers' problem. Reviewers use the deploy process as a proxy for three things they cannot measure directly: discipline, blast radius, and recoverability.

Discipline, because a team that ships to production from a laptop at midnight with no record tends to cut the same corners elsewhere. Blast radius, because if one person can push an unreviewed change to every customer at once, a single bad afternoon can take down the whole book of business. Recoverability, because the natural follow-up is always "and when that deploy breaks something, what happens next?"

None of this requires a large company's change-management process. At pre-seed and seed, reviewers expect a small team and a light setup. What they do not want to see is zero intent: no record of what shipped, no way to tell who shipped it, and no story for rolling it back. I have watched a clean seed round stall in confirmatory diligence over exactly this, not because the setup was small but because there was no setup at all.

### The three answers a reviewer wants

- Who can deploy, and is that list smaller than "everyone"?
- Is there any gate between a change and production, even a single required approval or a passing test suite?
- Is every deploy recorded somewhere you can read later: what changed, who triggered it, and when?

If you can answer those three in two sentences, you pass this part of the review. You do not need a platform team to get there.

## What good looks like at ten people

Keep it proportional. A team of three to ten engineers can satisfy every reviewer I have worked with using tools they already pay for.

Start with the gate. Protect your main branch so code reaches production through a pull request, not a direct push. Require the test suite to pass and at least one review on anything that touches money, auth, or customer data. That single rule converts "anyone can ship anything" into "changes are seen by a second person before customers are," which is the line reviewers draw between a gap and a control.

Next, make deploys legible. Your CI or hosting platform already logs every deploy with a commit, an author, and a timestamp. The task is not to build logging; it is to be able to find it and read it in the room. If a reviewer asks "show me the last ten deploys," you should be able to pull them up in under a minute. Treating each deploy as a visible event rather than a silent background job is a habit worth building early, and I wrote separately about why [treating deploys as real events](/post-deploys-are-an-event) pays off well before you raise.

Then decide who holds the keys. "Who can deploy" and "who can get into production" are different questions, and reviewers ask both. A contractor who left in the spring should not still be able to push to main, and a vendor you no longer use should not still hold admin on your pipeline. Separately from deploys, reviewers will probe [what production access you actually hand over](/post-diligence-production-access) during the review itself, so your internal access list should be clean before anyone outside sees it.

### The part founders skip: the rollback story

The deploy question almost always has a second half: when a release breaks production, how fast can you undo it, and have you ever actually done it? This is distinct from your database backups. Restoring lost data after a disaster is a different muscle from reverting a bad release, and I covered the data side in [what diligence expects from disaster recovery](/post-disaster-recovery-diligence).

For deploys specifically, the answer reviewers like is boring: "We redeploy the previous version from our pipeline, it takes about five minutes, and we did it last month when a migration ran slow." A rehearsed, recent, unremarkable rollback is worth more than any diagram. If you have never rolled back on purpose, do one this week in a quiet window so the answer is real rather than theoretical.

## How to prepare before the raise

Give yourself an afternoon. Turn on branch protection and a required review for sensitive paths. Pull up your last twenty deploys and confirm you can read who shipped what. Audit who can push to main and who has pipeline or production access, and remove anyone who should not be there. Do one deliberate rollback and write down how long it took.

That is the whole exercise. It costs nothing but attention, and it moves the deploy conversation from a red flag to a non-event. If you want a second read on where your own setup would raise questions, that is the kind of thing a short [technical teardown](/teardown) is built for, and if you are weeks away from a process starting, a [call to pressure-test your diligence readiness](/book-a-call) is worth more than another week of guessing.

## FAQ

### Do pre-seed startups really need deploy controls?

You need intent, not bureaucracy. A single required review on sensitive changes and a readable deploy history is enough at pre-seed. Reviewers penalize the absence of any control far more than they penalize a light one.

### Is requiring code review going to slow us down?

Marginally, and only on the changes that most deserve a second look. Scope the requirement to paths that touch auth, billing, and customer data rather than every change, and the friction stays near zero while the risk drops sharply.

### What if one founder is the only engineer?

Then say so plainly and show the compensating habits: a passing test suite as the gate, a readable deploy log, and a rehearsed rollback. Reviewers understand solo-builder reality; what they want is evidence you have thought about what happens when you are unavailable.

### Will reviewers want to see our actual deploy logs?

Often yes, at least a sample. They are checking that the logs exist and match your story, not auditing every line. Being able to open them quickly and narrate a recent deploy is the signal they are after.
