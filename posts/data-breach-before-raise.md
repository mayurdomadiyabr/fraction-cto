---
title: You had a data breach. What do you tell investors before the raise?
slug: data-breach-before-raise
date: '2026-12-05T02:59:54.579Z'
category: Fundraising
excerpt: >-
  A handled, disclosed breach is survivable in a raise. A hidden one is not.
  What to do and how to write it up.
description: >-
  How to handle and disclose a past data breach before fundraising: notification
  duties, the one-page summary, and what investors look for.
author: The founder of Fraction
readTime: 6
draft: false
---

You had a security incident that exposed customer data, and you are about to raise, or you are already in diligence. The instinct is to hope it does not come up. It will. Investors increasingly ask about security incidents directly, and the stock purchase agreement will almost certainly ask you to disclose any breach.

The direct answer: tell your investors, early and in writing, with the facts and what you changed. A breach that was contained, assessed, notified where required and fixed is survivable in a raise. A breach that was hidden and later discovered is the version that kills deals, because at that point the question is no longer about security. It is about whether the founders tell the truth.

This post covers what to do before the raise conversation, how to describe the incident, and what investors actually look for. It is not legal advice. Breach notification is a legal obligation in many places, and you should have counsel involved from the start.

## First, make sure the incident is actually handled

Before you think about investors, check that the basics are done. In my experience founders who are worried about how a breach will look in diligence have often skipped one of these.

### Contain and confirm scope

The access path is closed, credentials and keys involved are rotated, and you know with reasonable confidence which data was exposed, for which customers, over what window. "We think it was only a few records" is not a scope. A query against your logs that shows exactly which objects were read is.

### Assess notification duties

All 50 US states, plus DC and several territories, have breach notification laws. They differ on what counts as personal information and on timing; many use language like "without unreasonable delay" rather than a fixed number of days. If you process data of people in the EU or UK, GDPR Article 33 requires notifying the supervisory authority without undue delay and, where feasible, within 72 hours of becoming aware, unless the breach is unlikely to result in a risk to individuals. Your customer contracts and data processing agreements often add their own notice deadlines, sometimes shorter. The [Privacy Rights Clearinghouse 50-state survey](https://privacyrights.org/resources-tools/reports/data-breach-notification-laws-50-state-survey-2026-edition) is a useful starting map; counsel makes the actual call.

### Write the assessment down

Even if you conclude no notification was required, record why. A dated document that says what happened, what data was involved, who decided notification was or was not needed and on what basis is the single most valuable artifact you will have in diligence. Without it, a reasonable decision looks like an undocumented one.

### Fix the cause, not only the symptom

The bucket is private now. But why was it public? No review of infrastructure changes, no alert on public storage, an engineer with too-broad permissions. Investors will ask what changed. "We closed it" is the symptom. "Infrastructure changes now go through code review and we alert on any public bucket" is the cause.

## What investors are actually evaluating

Most experienced investors know that startups have incidents. They are not checking whether you have ever had one. They are reading three things.

**Judgment.** Did the team recognize the incident quickly, take it seriously and involve the right people? A two-day detection with a calm, documented response reads better than a perfect record that nobody can prove.

**Honesty.** Did the founders disclose it before being asked? Does the story match the logs and the customer communications? Any gap between what you say and what the evidence shows is the problem, not the incident.

**Residual risk.** Is there ongoing exposure: an open regulatory inquiry, a customer threatening to terminate, a likely claim? Is the root cause fixed, or could it happen again next month?

This is the same lens a reviewer brings to your [incident history](/post-incident-history-diligence) generally. A data exposure is simply the highest-stakes entry in it.

## How to tell your investors

Do it in writing, before or at the start of technical diligence, not when they find it. A one-page incident summary is enough. I use this structure:

1. **What happened.** Date, how it was discovered, the access path, in plain language.
2. **What was exposed.** Data types, number of records or customers, duration of exposure, and whether there is evidence the data was actually accessed or only accessible.
3. **What we did.** Containment, timeline of the response, notifications made (to regulators, customers, individuals) or the documented reason none were required.
4. **What we changed.** The root cause and the specific controls added since.
5. **Where it stands.** Any open inquiries, customer disputes or claims, and counsel's view of residual exposure.

Then put it on the disclosure schedule against the relevant representations. I wrote about how those reps work in [the tech reps in your round documents](/post-technical-reps-and-warranties-raise). A disclosed incident is a known, priced fact. An undisclosed one can turn into a breach of the agreement.

## Timing questions founders ask

### Should we delay the raise until it is resolved?

Usually no, unless there is a live regulatory investigation or a major customer dispute whose outcome you cannot estimate. A handled incident with a clear write-up does not need months of distance. An unhandled one will not get better by waiting, and the investor will ask about it either way.

### Should we tell investors before the term sheet or after?

If it is material, before. Disclosing a meaningful incident after the term sheet, during confirmatory diligence, invites the question of why you did not mention it earlier, and can reopen terms. The [confirmatory diligence](/post-confirmatory-diligence-term-sheet) post explains why late surprises are expensive. For a minor, well-documented event, the data room and schedule are a fine place, as long as it is there before anyone asks.

## A worked example

An illustrative composite. A 20-person health-adjacent SaaS company discovers that a staging database restored from a production snapshot was reachable from the internet for nine days. It held names, emails and appointment notes for about 4,000 users. Logs show two scans from unknown IPs and one query that read part of a single table.

The team closes access within an hour of discovery, rotates credentials and pulls the database logs. Counsel is engaged the same day, determines which state laws and customer contracts apply, and the company notifies affected users and two enterprise customers within the required windows. A written assessment is filed. The root cause is a restore script that copied production data into staging without masking and a security group left open by a contractor. Both are fixed: staging now uses synthetic data, and network changes require review.

Four months later the company enters Series A diligence. The founder sends the one-page summary to the lead investor in the first technical meeting. The investor's technical advisor reads the assessment, asks two follow-up questions about the masking pipeline, and moves on. The incident goes on the disclosure schedule. The round closes on schedule.

The counterfactual, where the investor's advisor found the staging snapshot policy in a code review and asked whether it had ever leaked, is the one founders should be afraid of.

## FAQ

### What if we are not sure whether it legally counts as a breach?

That is exactly the question for counsel, and it is often more nuanced than it looks: encrypted data, data that was accessible but not accessed, and different definitions of personal information all matter. Get the answer in writing either way.

### Do investors ask about breaches even if we do not mention one?

Yes. Security questionnaires, technical diligence calls and the round documents all ask. Assume the question is coming.

### Will a breach lower our valuation?

A handled, disclosed incident rarely moves valuation much on its own. Ongoing exposure, weak controls the incident revealed, or a credibility problem can. The work above reduces all three.

### Can someone help us prepare the write-up and the fixes?

Yes. Preparing the engineering side of a raise, including incident write-ups and the controls investors expect, is part of what we do. Start with a [technical teardown](/teardown) or [book a call](/book-a-call).
