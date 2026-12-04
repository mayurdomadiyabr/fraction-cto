---
title: 'Three pen test quotes, wildly different prices. How to choose'
slug: choosing-a-pen-test-vendor
date: '2026-12-04T02:38:06.177Z'
category: Vendors
excerpt: >-
  Fix the scope first, then compare tester-days, authenticated coverage, retest
  terms and the report. Price comes last.
description: >-
  How to compare pen test quotes: fixed scope, manual tester-days, authenticated
  multi-tenant testing, retest terms, and the deliverable.
author: The founder of Fraction
readTime: 6
draft: false
---

Pen test quotes for the same startup product can differ by several times, and the cheapest one is often a scanner run with a logo on the report. The way to choose is not price or badges alone. Fix the scope in writing first, then compare vendors on who actually does the testing, how much of it is manual, whether a retest is included, and what the report will look like to the customer or auditor who asked for it.

We have covered [whether you need a pen test before you raise](/post-pentest-before-raise). This post assumes you have decided you need one, usually because an enterprise customer or a SOC 2 auditor asked, and now have three quotes on the table.

## Start with who asked and why

The buyer of the report decides most of the choices. Before you talk to any vendor, write down three things.

### Who will read the report

An enterprise security team, a SOC 2 auditor, an investor, or just you. Each wants something different. A security team wants evidence the app was tested by people who know what they are doing. An auditor wants an independent test within the audit period. You want a list of real problems ranked by risk.

### Whether they require a specific standard

Some buyers, especially in the UK and in regulated sectors, ask for a CREST-accredited provider. If the requirement is written into a contract or a questionnaire, that narrows the field before price matters. If nobody requires it, accreditation is one signal among several.

### What has to be in scope

The usual startup scope is the web app, its API, and the cloud account it runs in. Mobile apps, admin panels, and third-party integrations are separate decisions. Write the scope as a list of URLs, environments, user roles, and the cloud account, and send the same list to every vendor. Quotes on different scopes cannot be compared.

## The five things that make quotes differ

Once scope is fixed, quotes still vary. These five factors explain most of the gap.

### Manual testing versus automated scanning

A scanner finds known patterns: missing headers, outdated libraries, obvious injection points. A human tester finds the things that hurt startups most, such as one customer being able to read another customer's data by changing an ID in a request. Ask each vendor how many tester-days are manual and what tools they run. A quote with no tester-days stated is a scan.

### Who the tester is

A firm's accreditation does not mean the person on your job holds a certification. Ask for the name or at least the seniority and certifications of the tester assigned, and whether that person will be on the kickoff call.

### Authenticated testing across roles

Most serious findings in multi-tenant SaaS sit behind the login. Make sure the quote covers testing as at least two tenants and every role you have (admin, member, read-only). If a vendor only tests the logged-out surface, you are paying for the least useful part.

### Retest included or extra

A retest checks that your fixes worked. Customers and auditors increasingly want to see findings marked as remediated, not just a list of open issues. Ask whether one retest is included and within what window. An extra retest priced later is a common way a cheap quote stops being cheap.

### The deliverable

Ask for a sample report. You want an executive summary a non-technical buyer can read, findings ranked by severity with clear reproduction steps, and a short attestation letter you can share without handing over the full report. Sharing a full report with open findings is a mistake we see often; the [pen test before you raise](/post-pentest-before-raise) post covers why.

## Rules of engagement matter more than founders expect

A good vendor will ask you questions before testing, and that is a good sign. Expect to agree on:

- **Environment.** Staging that mirrors production is safer. If you only have production, agree on what the tester may not do, such as mass-deleting data or load testing.
- **Test accounts and data.** Seeded tenants, not real customer data.
- **Stop conditions.** What happens if the tester finds a critical issue on day one. You want a phone call that day, not a line in a report two weeks later.
- **Timing and contacts.** Dates, testing hours, and a named person on your side who can be reached.

A vendor that does not raise any of this is telling you how careful it will be with your systems.

### Illustrative example

This is a composite, not one client. A Series A B2B SaaS company gets three quotes after an enterprise prospect asks for a recent pen test. Quote A is the cheapest and promises a report in three days. Quote B is mid-priced with eight manual tester-days, two tenants, and one retest. Quote C is the most expensive, CREST-accredited, with ten tester-days but no retest.

The founder asks the prospect's security team what they need. They need a third-party test within the last 12 months, authenticated, with critical and high findings remediated. Accreditation is not required. Quote A has no stated tester-days and tests unauthenticated only, so it is out. Quote B meets every requirement. Quote C would too, with a retest added at extra cost. The founder picks B. The test finds a cross-tenant data exposure in an export endpoint, which is fixed and retested within three weeks, and the attestation letter goes to the prospect.

## Questions to send every vendor

Paste these into the same email to each shortlisted vendor so the answers line up:

1. How many manual tester-days are in this quote, and what tools do you also run?
2. Who will do the testing, and what certifications do they hold?
3. Will you test authenticated, as multiple tenants and every role we list?
4. Is a retest included, and within what window after the report?
5. Can we see a redacted sample report and a sample attestation letter?
6. What is your process if you find a critical issue during testing?
7. What methodology do you follow, for example the [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)?

## FAQ

### Do I need a CREST-accredited provider?

Only if a customer, auditor, or contract requires it. Otherwise judge the vendor on tester experience, manual effort, retest terms, and report quality.

### Can I use a bug bounty instead of a pen test?

Not when a customer or auditor asks for a pen test. A bounty is ongoing and uneven in coverage; a pen test is a scoped, time-boxed, documented test. They complement each other.

### How often should we redo it?

Most buyers ask for a test within the last 12 months, plus a new one after a major change such as a new product surface or architecture. Treat yearly as the common default, not a law.

### Should the tester get access to our code?

A grey-box test, where the tester has documentation and test accounts, and sometimes code, usually finds more in the same number of days. It is worth offering if the vendor supports it.

If you want help scoping the test or reading the quotes before you sign, [book a call](/book-a-call). It is the kind of short, specific decision our [pricing](/pricing) is built around.
