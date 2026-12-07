---
title: Do you need a trust center yet?
slug: do-you-need-a-trust-center-yet
date: '2026-12-07T04:34:17.510Z'
category: Knowing when
excerpt: >-
  When a security trust center earns its place at an early startup, what to
  publish first, and the cheaper setup that works before your audit.
description: >-
  When an early startup needs a security trust center, what goes on it, and the
  cheaper security page that works until then.
author: The founder of Fraction
readTime: 6
draft: false
---

Short answer: you need a trust center once you are answering the same security questions for more than a couple of deals a month, or once you have a SOC 2 report that buyers keep requesting. Before that, a plain security page on your site and a well-kept answers document do the job for free. A trust center is a distribution tool for security work you have already done. It does not replace the work.

The question usually comes after a founder sees a competitor's polished trust portal and assumes that is why the competitor wins enterprise deals. It is rarely the reason. Buyers buy because the security review went smoothly. A trust center helps the review go smoothly only when there is something real behind it.

## What a trust center is

A trust center is a page, usually at a subdomain like trust.yourcompany.com, where a software vendor publishes its security and compliance material for customers and prospects. A typical one has:

- A short overview of how you handle security, data and access.
- Your certifications and attestations, such as SOC 2 or ISO 27001.
- Public policies or policy summaries.
- Your list of sub-processors.
- Gated documents, most often the full SOC 2 report, available after the visitor accepts an NDA.

The gating matters. A SOC 2 report contains detail about your controls that you do not want sitting on the open internet, so most vendors share it behind a click-through NDA or a signed mutual NDA. [GitLab's trust center guide](https://handbook.gitlab.com/handbook/security/security-assurance/field-security/trust_center_guide/) describes this clickwrap pattern, and many compliance tools offer the same flow: the visitor requests access, accepts the NDA, someone on your side approves, and the document is released.

The job a trust center does is self-service. Instead of a sales engineer emailing the same PDF and answering the same twenty questions for every deal, the buyer's security team finds most of it themselves.

## Why most early startups do not need one yet

If you have not been through SOC 2 or a similar audit, a trust center has very little to show. A page that lists "SOC 2: in progress" next to a handful of policy titles looks like what it is: an early company dressing up. Experienced security reviewers will still send you their questionnaire.

What helps at this stage is cheaper and more honest:

- A security page on your main site that says, in plain language, where your data is hosted, how it is encrypted, who on your team has production access, how you handle access when someone leaves, and how to report a vulnerability.
- A single internal document with your best current answers to the questions buyers ask most, kept up to date by one owner.
- A current list of the vendors that process customer data. I wrote about building that list in [the vendor inventory you need before enterprise](/post-vendor-inventory-before-enterprise).

That combination answers most early security reviews, and it becomes the content of your trust center later.

## The stages, and what each one needs

### Before your first security review

A short security page and a contact address for security questions. That is all. Spend the effort on the controls themselves: single sign-on or MFA on every admin tool, no shared logins, and a clear list of who can touch production.

### First enterprise questionnaires

Now the answers document earns its place. Every time you answer a questionnaire, copy the good answers into it. After three or four questionnaires you will find that most questions repeat. The pattern is the same one I described in [the security questionnaire that stalls your biggest deal](/post-security-questionnaire-deal): speed and specificity win, and they come from having answers ready.

### SOC 2 report in hand

This is the natural moment for a trust center. You have a report buyers will ask for, you need a controlled way to share it under NDA, and you can show real evidence instead of promises. If you are deciding whether that audit is worth doing at all, start with [whether you need SOC 2 to raise](/post-soc2-to-raise).

### Many deals a month

At volume, a trust center pays for itself in sales-engineering hours. Features such as access logs, NDA tracking and watermarked downloads start to matter, because you want to know which prospects actually read your report.

## Build it yourself or buy a tool

You can build a basic trust center as a static page on your own site in an afternoon. The hard part is the gated document flow, and for a few requests a month, "email us and we will send the report after you sign our NDA" is completely fine.

Many compliance automation platforms include a hosted trust center, sometimes bundled with the SOC 2 tooling you may already be paying for. If you already use one, turning on its trust center is often the cheapest path. Paying separately for a standalone trust center product before you have a report to share is usually money spent too early.

Whatever you choose, keep it accurate. A trust center that lists a sub-processor you dropped six months ago, or a policy that no longer matches what your team does, is worse than none, because buyers treat it as a written claim. When your vendor list changes, the trust center should change the same week; see [how sub-processor change notices work](/post-vendor-subprocessor-change-notice).

## Signs you need one now

- You hold a SOC 2 or ISO 27001 report and send it to more than a few prospects a month.
- Sales engineers or founders spend hours a week on repeat security questions.
- Prospects ask "do you have a trust portal?" during procurement.
- You lose days on each deal waiting for NDAs before you can share documents.

If none of these are true, write the security page and the answers document, and come back to this later.

## A worked example

A composite from several companies I have worked with: a 12-person B2B startup with four enterprise deals in flight was answering a 150-question questionnaire for each one, and the CTO was spending most of a week per deal on it. They had no audit report yet.

They did not need a trust center. They needed an answers library. After the second questionnaire, the CTO built one, and the third and fourth took about a day each. Eight months later, with a SOC 2 Type 1 report in hand, they turned on the trust center that came with their compliance tool, using the library as its content. The trust center made sense then because there was finally something worth gating.

If you are about to spend money on security tooling to unblock a deal, it is worth a second opinion first. [Book a call](/book-a-call), or look at how a fractional engagement is priced on the [pricing page](/pricing).

## FAQ

### What is the difference between a trust center and a security page?

A security page is a public summary of your practices. A trust center adds certifications, policies, sub-processor lists and gated documents such as your SOC 2 report, usually with an NDA flow.

### Should our SOC 2 report be public?

Generally no. Most vendors share the full SOC 2 report only under NDA. A SOC 3 report is designed to be public if you want something open.

### Does a trust center replace security questionnaires?

No. Many buyers will still send their own questionnaire. A good trust center shortens it, because their team can answer many questions from your published material first.

### Can we launch a trust center before our audit finishes?

You can, but it will have little to show. A clear security page is usually more credible until the report exists.

### Who should own the trust center?

One named person, usually whoever owns security or compliance. Without an owner, the content drifts out of date.
