---
title: Do you need a VPAT yet?
slug: do-you-need-a-vpat-yet
date: '2026-12-07T04:34:17.236Z'
category: Knowing when
excerpt: >-
  When a startup needs an Accessibility Conformance Report, which VPAT edition
  to use, and why an honest report beats an all-green one.
description: >-
  When your startup needs a VPAT or accessibility report, which edition to pick,
  and how to write one buyers will trust.
author: The founder of Fraction
readTime: 6
draft: false
---

Short answer: you need a VPAT, or more precisely a filled-in Accessibility Conformance Report, the first time a buyer who must care about accessibility asks for one. That usually means a US federal agency, a state or local government, a university, or a large company with a procurement checklist. Before that request shows up, you do not need the document. You do need to stop shipping accessibility debt, because the report will only be as good as the product it describes.

I see this question arrive the same way every time. A founder is three weeks into a promising deal with a public university or a county agency, procurement sends a vendor packet, and one line says "please provide your current VPAT." Nobody on the team knows what that is. Someone finds a template, fills in "Supports" on every row, and sends it. That is the worst possible outcome, and it is avoidable.

## What a VPAT actually is

VPAT stands for Voluntary Product Accessibility Template. It is a free template published by the Information Technology Industry Council (ITI). When you fill it in for your product, the result is called an Accessibility Conformance Report, or ACR. Buyers often say "VPAT" when they mean the filled-in report.

The current template, VPAT 2.5, comes in four editions:

- **508 edition**, for selling to the US federal government under Section 508.
- **WCAG edition**, the usual choice for private-sector buyers and US state and local buyers, mapped to the Web Content Accessibility Guidelines.
- **EU edition**, mapped to the European standard EN 301 549.
- **INT edition**, which covers all three in one document.

The US government's own guidance on [how to create an ACR with the VPAT](https://www.section508.gov/sell/how-to-create-acr-with-vpat/) says federal sellers should use the Revised Section 508 edition or the INT edition. If you sell into more than one market, the INT edition saves you from maintaining three reports.

Each row of the report is a success criterion, and you answer it with one of a few fixed terms: Supports, Partially Supports, Does Not Support, or Not Applicable, plus remarks that explain the answer. The remarks are where buyers actually read.

## Why the request is getting more common

Two things are pushing accessibility into early-stage deals.

First, public-sector buyers have hard rules. The US Department of Justice finalized a rule under Title II of the ADA that requires state and local government web content and mobile apps to meet WCAG 2.1 Level AA. The original compliance date for larger entities was April 24, 2026. In April 2026 the DOJ published an [interim final rule extending the deadlines by one year](https://www.govinfo.gov/content/pkg/FR-2026-04-20/html/2026-07663.htm), but it did not change the standard. Those governments buy software, and they are passing the requirement down to vendors in procurement.

Second, Europe. The European Accessibility Act now applies to a range of digital products and services sold to consumers in the EU, and EN 301 549 is the reference standard. I covered what that means for investors looking at your company in [the EU Accessibility Act in diligence](/post-eu-accessibility-act-diligence).

Neither of these means every startup needs a report today. It means the request will show up earlier in your sales motion than it used to, especially if your buyers are schools, hospitals, governments or enterprises.

## The stages, and what each one needs

### Selling to startups and SMBs

You almost certainly do not need an ACR. Nobody will ask for one. What you should do is cheap: use semantic HTML, label your form fields, keep visible focus states, check color contrast in your design tokens, and make sure every core flow works with a keyboard. If you have a design system, this is where it pays off. I wrote about when that is worth building in [do you need a design system yet](/post-do-you-need-a-design-system-yet).

### First enterprise, education or public-sector deal

This is when the request arrives. You have two honest options.

The first is to commission an audit. An accessibility specialist tests your product against WCAG 2.1 or 2.2 AA, using screen readers and keyboard-only testing as well as automated tools, and writes the ACR from the findings. Pricing varies a lot with product size, so get two quotes and ask exactly which flows are in scope.

The second is to write the report yourself after doing real testing. This is cheaper and can be fine for a small product, but it only works if someone on the team understands WCAG well enough to answer each row truthfully.

Either way, pick the WCAG edition unless the buyer named another one, and write it for the version of the product you actually ship.

### Repeat public-sector or enterprise sales

Now the ACR is a sales asset. Date it, version it, and refresh it after major UI changes, typically once a year. Put accessibility checks into code review and add automated checks in CI so the next report does not reveal a year of regressions.

## The mistake that costs the deal

The expensive mistake is a report that says "Supports" everywhere. Experienced procurement and accessibility teams test vendor claims. When they find a modal that traps keyboard focus on a row you marked "Supports", you lose credibility on every other answer in your security and compliance packet too.

A truthful report with several "Partially Supports" rows and a short remediation plan is far more persuasive. Buyers expect early products to have gaps. They want to see that you know where the gaps are and when they will close. This is the same dynamic I described in [the security questionnaire that stalls your biggest deal](/post-security-questionnaire-deal): accurate and specific beats confident and vague.

A good remark looks like this: "Partially Supports. Data tables in the reporting view do not expose column headers to screen readers. Fix scheduled for the March release." That sentence wins more trust than a column of green.

## Signs you need one now

- A buyer, procurement team or RFP has asked for a VPAT or ACR.
- Your pipeline includes universities, school districts, state or local agencies, or federal buyers.
- You sell consumer-facing digital services into the EU.
- A large customer's vendor onboarding form has an accessibility section.

If none of these are true, spend the effort on fixing the basics in the product instead. If one is true, start now, because a real audit plus fixes can take weeks.

## What I would do this month

1. Run an automated checker across your five most used screens and fix the obvious failures: missing labels, low contrast, images without alt text.
2. Tab through your signup, login and core workflow with no mouse. Fix anything you cannot reach or escape.
3. Spend an hour with a screen reader on the same flows.
4. Decide who owns accessibility. If nobody does, it will regress.
5. When a buyer asks, get a proper audit and write the ACR from its findings.

If you have a public-sector deal on the table and are not sure what to send, that is exactly the kind of call I take. [Book a call](/book-a-call) and bring the procurement packet.

## FAQ

### Is a VPAT legally required?

No law requires you to publish one. It is a procurement document. But the buyers who ask for it often operate under legal accessibility requirements, so without one you may simply not be able to sell to them. This is not legal advice; check with counsel for your situation.

### Which VPAT edition should a startup use?

Use the edition the buyer names. If they do not specify, the WCAG edition fits most US private and state or local buyers, and the INT edition fits if you sell to the federal government or the EU as well.

### Can we fill in the VPAT ourselves?

Yes, if someone on your team has actually tested the product against each WCAG criterion. A self-written report based on guesses is worse than no report.

### How often should we update our ACR?

After any significant UI change, and at least once a year if you sell to buyers who request it. Always put the product version and date on the report.

### What if our product fails many criteria?

Say so, with remarks and a dated remediation plan. Buyers accept known gaps far more readily than claims that do not survive testing.
