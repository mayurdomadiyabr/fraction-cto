---
title: Your customer asks how you vet vendors. A spreadsheet will do
slug: vendor-inventory-before-enterprise
date: '2026-12-04T02:38:04.479Z'
category: Vendors
excerpt: >-
  An enterprise buyer asks how you assess your vendors. One risk-tiered
  inventory built in an afternoon answers it well.
description: >-
  How a startup under 30 people can answer "how do you assess your vendors" with
  one risk-tiered vendor inventory, built in an afternoon.
author: The founder of Fraction
readTime: 5
draft: false
---

Sooner or later an enterprise prospect will ask "how do you assess your vendors?", and most startups under 30 people have no answer beyond "we use reputable tools". You do not need a third-party risk platform to answer it well. You need one spreadsheet listing every vendor that touches customer data, production, or money, a simple risk tier for each, and a short record of what you checked. That takes an afternoon to build and covers most of what a security questionnaire, and later a SOC 2 auditor, will look for.

This post is for founders getting their first serious security questionnaires. It covers what buyers mean by vendor risk, what to put in the inventory, and how to keep it alive without a compliance hire.

## What the buyer is really asking

When a security team asks about your vendors, it is worried about one thing: its data reaching a company it has never heard of, through you. It wants to know that you know who has its data, that you chose those vendors with some care, and that you would notice if one of them became a problem.

SOC 2 puts this in one line. Criterion CC9.2 says the entity "assesses and manages risks associated with vendors and business partners", as quoted in guides such as [ISMS.online's CC9.2 explainer](https://www.isms.online/soc-2/controls/risk-mitigation-cc9-2-explained/). The criterion does not prescribe a method. Auditors typically look for an inventory, some form of risk tiering, checks before onboarding important vendors, periodic review, and clean offboarding. Those specifics are common practice, not the criterion's wording, so confirm what your auditor expects if you are going for an audit. If you are not sure you are, read [whether you need SOC 2 to raise](/post-soc2-to-raise) first.

## What goes in the inventory

One row per vendor. Keep the columns few enough that someone will actually maintain them.

### The columns we use

- **Vendor and what it does.** "Stripe, payments", "Postmark, transactional email".
- **Owner.** The person who answers for this vendor internally.
- **Data it touches.** None, internal only, customer personal data, or customer content.
- **Access it holds.** API keys, OAuth tokens, admin on your cloud, or nothing.
- **Tier.** High, medium, or low, from the rules below.
- **Evidence.** Link to its SOC 2 report or security page, its DPA, and the date you last looked.
- **Exit note.** One line on what happens if it disappears tomorrow.

### How to find every vendor

Founders always undercount. Pull three lists and merge them: the company card and bank statements for the last 12 months, the SSO or Google Workspace app list, and the third-party services referenced in your code and infrastructure config. Expect to find tools nobody remembers adding, including some with [company-wide access](/post-apps-with-company-wide-access) granted by an early employee.

## A three-tier rule that is good enough

Do not over-engineer the tiers. This is the rule of thumb we use with clients.

### High

The vendor stores customer personal data or customer content, holds credentials into your production systems, or would take your product down if it failed. Your cloud provider, database host, auth provider, payments, and any AI provider receiving customer content usually land here.

### Medium

The vendor touches internal or limited customer data, or a failure would hurt but not stop the product. Analytics, error tracking, support tools.

### Low

No customer data and no production access. Design tools, project management for internal work, most marketing tools.

For high-tier vendors, keep their SOC 2 report or equivalent, their DPA, and a note on where the data lives. For medium, a security page and DPA are usually enough. For low, the row itself is the record.

## Keeping it alive

An inventory built for one questionnaire and never touched again is worse than none, because your answers drift away from the truth. Three habits keep it current.

1. **Add a row before the card is charged.** New tools get a row and a tier before anyone signs up with company data. The owner fills it in; it takes two minutes.
2. **Review high-tier vendors once a year.** Pull the latest report, check the DPA has not changed, and update the date. Annual review is a common template rather than a fixed rule, but it is what most buyers expect to hear.
3. **Log vendor notices.** Sub-processor changes, price changes, acquisitions, and incidents get one line. Our post on [vendor sub-processor notices](/post-vendor-subprocessor-change-notice) has a ten-minute routine for the most common one. An acquisition is a separate trigger; see [when a critical vendor gets acquired](/post-critical-vendor-acquired).

Offboarding belongs here too. When you drop a vendor, revoke its keys and tokens, request data deletion if it held customer data, and mark the row closed with a date. Forgotten credentials at a vendor you stopped paying are a classic finding.

### Illustrative example

This is a composite of a few clients. A 22-person B2B SaaS company receives a 180-question security questionnaire from a large prospect. Section 9 asks for a list of sub-processors, how vendors are assessed, and how often. The founder thinks the company uses about 15 tools. The card statement, the Workspace app list, and a grep of the infrastructure config turn up 41.

Tiering takes an hour: 7 high, 12 medium, 22 low. Four low-tier tools nobody uses are cancelled on the spot. Two medium-tier tools turn out to receive full customer records through a webhook an engineer set up for debugging, which moves them to high and gets the webhook trimmed. The questionnaire answer becomes a short paragraph describing the inventory, tiers, and review cadence, plus the list of high-tier sub-processors. The prospect's security team asks one follow-up question instead of ten.

## What not to do

Do not buy a vendor-risk platform at this stage. The spreadsheet is the platform until a compliance hire or an audit says otherwise. Do not send long questionnaires to your own vendors either; for the big providers, their published SOC 2 report or trust page is the answer, and asking them to fill in your form wastes everyone's time. And do not list low-tier tools as sub-processors in your customer DPA. Only vendors that process customer personal data belong there.

## FAQ

### Is a spreadsheet really acceptable to enterprise buyers?

In our experience, yes, at seed and Series A. Buyers care that the list exists, is current, and is risk-based. The tool it lives in matters much less.

### How is this different from our sub-processor list?

Your sub-processor list is the subset of vendors that process your customers' personal data. The inventory covers every vendor with data, access, or uptime impact, including internal tools.

### Who should own it?

Whoever owns security, which at a small company is usually the CTO or a senior engineer. Each vendor row still has its own owner.

### How long does the first version take?

An afternoon for most startups under 30 people, most of it spent finding vendors from the card statement and app lists.

If a questionnaire is sitting on your desk now, [book a call](/book-a-call) and we will help you build the inventory and the answers together. Our [comparison](/comparison) page explains how this fits a fractional engagement versus a full-time hire.
