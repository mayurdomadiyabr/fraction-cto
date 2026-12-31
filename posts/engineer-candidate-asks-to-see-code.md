---
title: Your engineer candidate asks to see the code. Show them?
slug: engineer-candidate-asks-to-see-code
date: '2026-12-31T03:13:56.138Z'
category: Hiring
excerpt: >-
  Usually yes, on a shared screen and late in the process. What to show, what to
  keep back, and what their reaction tells you.
description: >-
  A senior engineer wants to see your codebase before signing. How to run the
  session safely, and when to say no.
author: The founder of Fraction
readTime: 7
draft: false
---

In most cases, say yes. Show the code on a shared screen, for an hour, late in the process, with someone who knows it. Do not send a copy or give repository access. A senior engineer who asks to see the codebase before signing is doing what you would do before buying a house, and how you respond tells them something about working for you.

Two things usually hold founders back: fear that the idea will leak, and embarrassment about the state of the code. The second one is the more common and the less useful.

## Why good candidates ask

An engineer who joins you will live inside this code for years. The job post says "modern stack, small team, high ownership". The code says whether there are tests, whether anything is written down, and whether the last three people left in a hurry.

They are usually trying to answer four questions:

- **Is this what I was told?** If you said the product is live and stable, does the code look like something that is live and stable?
- **What will my first six months be?** Building new things, or repairing old ones?
- **Can I change things here?** Code that nobody dares to touch is a different job from code that is merely untidy.
- **Do they know what they have?** A founder who says "the billing part is bad and we know it" is easier to join than one who says that everything is great.

It is also one of the better [questions a candidate can ask you](/post-engineer-interview-questions-they-ask). Somebody who accepts a first-engineer job without any curiosity about the existing product should worry you a little more than somebody who asks.

## What you are really risking

Be specific about the danger, because it decides how you share.

**Copying the product** is a small risk from an hour on a screen. An engineer can learn how you approached something. They cannot walk away with a working system, and your customers, data and speed are not in the repository.

**Secrets in the code** are a real risk. Passwords and keys that were pasted into files years ago can be read off a screen. If you are not sure whether there are any, find out before the session, and for your own sake too. The background is in [secrets in git history](/post-secrets-in-git-history-diligence).

**Customer data** is a real risk. Test files and sample databases sometimes contain real names. Nobody outside the company should see those, candidate or not.

**A candidate who works for a competitor** is a special case. If their current employer sells against you, wait until they have accepted in principle, and keep the pricing logic and roadmap off the screen.

A repository copy on a stranger's laptop carries all four risks, and you cannot take it back. A guided session carries very little of any.

## When to do it

After the final interview and before the written offer, or together with the offer. At that point you both want this to work, and only one or two people will ever get this far.

Doing it in the first round wastes your team's time. Refusing until after they have signed is worse. If the code is a shock, you have hired a person who begins the job feeling misled, and engineers who are in demand do not need to stay.

## How to run the hour

Have your engineer, your agency lead or your fractional CTO drive. If none of them exists, a candidate can still be shown the running product and the repository's file list, but say openly that nobody here can explain the code. That is an important fact about the job.

A workable plan:

1. **Ten minutes on the map.** What the main parts are, where it is hosted, what outside services it depends on.
2. **Fifteen minutes on one ordinary feature.** Follow it from the screen to the database. Pick something normal, not the showpiece.
3. **Fifteen minutes on the worst part.** Choose it yourself and say why it is like that. This is the part they will remember.
4. **Ten minutes on how a change goes live.** Who reviews it, what checks run, how long it takes, and what happens when it goes wrong.
5. **Ten minutes for their questions.**

Agree on simple ground rules beforehand: no recording, no screenshots, no copy afterwards. If you want a short confidentiality agreement signed first, this is a reasonable moment for one. Keep it to a page. An agreement that restricts where they may work next will cost you the candidate.

If the code was built by an agency and you have never had the repository in your own account, this request will expose it. Fix that first, using [the steps for getting your code from the agency](/post-agency-repo-access-during-build).

## What if the code is bad?

Then say so before they find it. Nearly every early product has parts that its owners would not write again, and experienced engineers know this. What puts them off is not the mess. It is discovering that you did not know, or knew and kept quiet.

Compare two openings:

- "The code is in pretty good shape, just needs some clean-up."
- "The order part was built in a rush by a contractor, and changing it breaks things about once a month. We expect you to spend part of the first quarter there. The rest is fine."

The second one describes a job. It gives the candidate a problem to think about and gives you a fair starting point for the [first weeks](/post-onboarding-first-engineer).

If you cannot describe the state of your code in two sentences like that, get an outside view before you interview finalists. A [technical teardown](/teardown) produces that description, and it doubles as the first task list for the new hire.

## What you learn from watching them

You are not the only one being shown something. Notice how the candidate reacts.

**Good signs.** They ask why before they judge. They want to know how many people use a feature before they criticize it. They notice something that works well. When they see the worst part, they ask what it costs you today.

**Worrying signs.** They propose rewriting everything within the first twenty minutes. They mock whoever wrote it. They ask only about tools and never about customers. A person who calls for a full rewrite after an hour is showing you how they will make the next big decision as well.

You can follow all of this without reading a line of code. If you want a structure for it, [how to screen an engineer for judgment](/post-screen-engineer-for-judgment) uses the same signals.

## When it is right to say no

- They ask in the first conversation, before you know whether they are serious. Say "yes, at the final stage".
- They want a copy to look at over the weekend. Offer a second session instead.
- They would like to "fix something small" in your live code as a trial. That is work, so treat it as a [paid trial](/post-paid-trial-first-engineer) with an agreement about who owns the result.
- A customer contract forbids outsiders from seeing the system. Show the structure and describe the rest.

In each case give the reason and the alternative in the same sentence. A flat "we do not do that" makes people assume the worst about the code.

If you have a finalist asking to see the code and nobody on your side who can host the session, [book a call](/book-a-call). It is a normal thing to borrow a technical lead for.

## FAQ

### Should the candidate sign an NDA first?

It is optional for a guided session and sensible if you plan to show something unusual. Keep it short and limited to confidentiality. It does not replace the practical limits: no copy, no recording, no secrets on the screen.

### We have no code yet. What do we show?

Show what exists: designs, a prototype, customer interviews, a list of decisions already made. For a first engineer on an empty project, the thing to inspect is how clear you are about what gets built first.

### The code was written mostly by AI tools. Does that matter?

Tell them, because they will see it quickly. The useful information is who reviewed it, whether there are tests, and which parts nobody has read closely.

### What if they turn us down after seeing it?

Ask what decided it, and thank them for the answer. If two finalists name the same problem, it is the most useful free advice you will get this quarter, and it is better to hear it now than from someone resigning in month three.
