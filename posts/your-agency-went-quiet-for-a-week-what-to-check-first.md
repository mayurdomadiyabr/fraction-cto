---
title: Your agency went quiet for a week. What to check first
slug: your-agency-went-quiet-for-a-week-what-to-check-first
date: '2026-12-11T04:26:42.013Z'
category: Vendors
excerpt: >-
  Silence from a build team is rarely neutral. Before you panic or fire anyone,
  here is how to read the quiet and what to protect while you find out.
description: >-
  Your dev agency stopped responding. The likely reasons, how to read the
  silence, and the access and assets to secure before the relationship goes
  sideways.
author: The founder of Fraction
readTime: 6
draft: false
---

The replies used to come within hours. Now it has been a week. A Slack message sits unread, the Thursday call was rescheduled twice, and the last build you saw was a while ago. Nothing has been said, which is somehow worse than a bad update. You are left guessing whether this is a busy stretch or the start of something going wrong.

Short answer: silence from a build team is rarely neutral, but it is usually recoverable if you act in the right order. Do not fire off an angry email and do not sit quietly hoping it passes. Read the likely cause, send one clear written message with a deadline, and quietly confirm you hold the access and assets you would need if this does go sideways. The relationship may well survive. Your position should not depend on it.

## What silence usually means

Most vendor silence has a mundane cause. Knowing the common ones helps you calibrate your response instead of assuming the worst.

- The team is heads-down on a hard problem and has gone quiet because there is nothing clean to report. Frustrating, but benign.
- Your developer got reassigned to another client's emergency, and nobody told you, because [agencies rotate people between accounts](/post-agency-developer-rotation) and your work slid down the queue.
- A payment dispute or a cash-flow problem on their side has cooled their enthusiasm, and they are avoiding the conversation.
- The agency is in real trouble - losing staff, losing clients, or winding down - and you are hearing the early silence of a business that is struggling.

The first two are normal and fixable. The last two are the ones that cost you, and they are exactly why you confirm your position before you know which situation you are in.

### Read the pattern, not the single week

One quiet week during a heavy build is noise. What you are looking for is a pattern: calls rescheduled more than once, questions answered with vague reassurance instead of specifics, commits or deploys that have stopped, invoices that still arrive on time while the work does not. A team that is busy but fine will still ship something and still answer a direct question. A team in trouble goes quiet in both directions at once - no work and no straight answers.

## Send one clear message, not ten anxious ones

Resist the urge to flood them. Send a single written message - email, so there is a record - that does three things: states what you have noticed without accusation, asks three specific questions, and sets a concrete deadline for a reply.

Specific beats emotional. "Haven't heard from you, everything ok?" invites another vague reassurance. "Can you confirm by Thursday: what shipped since the 1st, the current ship date, and whether our developer is still assigned full time?" forces real answers. The reply, or the lack of one, tells you which situation you are in faster than any amount of worrying.

Keep it written on purpose. If this relationship does sour, you want a clear paper trail of you raising concerns professionally and them responding or not. That record matters later, especially if money or ownership ends up disputed.

## Protect your position while you wait

This is the part founders skip, and it is the part that saves them. Regardless of how the silence resolves, confirm - calmly, today - that you control the things you would need if the relationship ended tomorrow.

1. Code. You, not the agency, should own the repository and be an admin on it. If the code lives only on their machines or in a repo you cannot access, fixing that is urgent and should happen before any confrontation.
2. Infrastructure. Cloud accounts, domains, the app store listing, and production access should be in your name. If any of these sit under the agency's account, you have a dependency that a bad breakup can hold hostage.
3. Credentials and keys. API keys, third-party service logins, and anything needed to run or deploy the product should be documented and in your possession.

You are not being paranoid; you are being prepared. If the silence was just a busy week, you have lost nothing by checking. If it was the start of a wind-down, you have just avoided the far worse problem of discovering you cannot access your own product. This is the same instinct that makes a clean [handoff plan](/post-agency-handoff-plan) worth agreeing at the start of any build, not the end.

## When to escalate and when to walk

If the deadline passes with no reply, escalate once: contact the agency owner or principal directly, not your usual contact, and reference your written message. A functioning business will respond to its owner being pulled in. If that also gets silence, treat it as your answer. Begin the exit in earnest - confirm every piece of access from the list above, line up who could take over the code, and stop any further payments until you have what you are owed.

Most silences do not reach that point. But the founders who come through a vendor going dark without lasting damage are the ones who secured their position early, while they were still hoping it was nothing.

## How I handle it for founders

When a founder tells me their agency has gone quiet, my first move is not the angry email. It is the access audit - repo, cloud, domain, keys - because that is the thing that gets harder to fix the longer the relationship deteriorates. Then one written message with specific questions and a deadline. Then we read the reply and decide whether this is a build team under pressure or a relationship to exit. If it is an exit, having the access squared away turns a crisis into an inconvenience. If you want a second read on where your real exposure is, that is a short [call worth booking](/book-a-call) before you send anything.

## FAQ

### My agency stopped responding. Should I assume the worst?

No. Most silence is a busy stretch or a quietly reassigned developer. But because the costly causes - cash trouble or a wind-down - look the same at first, confirm you control your code, infrastructure, and credentials now, while you still can, regardless of which it turns out to be.

### What should my first message say?

Send one written email that states what you have noticed without accusation, asks three specific questions - what shipped recently, the current ship date, whether your developer is still assigned - and sets a concrete reply deadline. Specific questions force real answers; vague ones invite more reassurance.

### What access should I secure right away?

Ownership and admin of the code repository, cloud accounts, domains and app store listings in your name, and possession of API keys and service credentials. If any of these sit only under the agency's control, fixing that is more urgent than the confrontation itself.

### When should I start looking for a replacement?

When a clear written message with a deadline goes unanswered and a direct escalation to the agency's owner also gets silence. At that point treat the lack of reply as the answer, secure every piece of access, and line up who could take over the code before you stop payments.
