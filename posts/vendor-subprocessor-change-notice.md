---
title: Your vendor added a sub-processor. When should you object?
slug: vendor-subprocessor-change-notice
date: '2026-12-04T02:38:05.160Z'
category: Vendors
excerpt: >-
  That sub-processor update email is your GDPR window to object. Most need no
  action; four kinds of change do.
description: >-
  What a vendor sub-processor notice means under GDPR Article 28, the four
  changes worth objecting to, and a ten-minute routine for the rest.
author: The founder of Fraction
readTime: 6
draft: false
---

If a vendor emails you a "sub-processor update", it is telling you that another company is about to handle personal data you put into that vendor's product. Under GDPR, that notice is your chance to object before the change takes effect. Most of the time the right move is to log it and do nothing. But some changes matter, mostly new countries, AI providers, and anything that breaks a promise you made to your own customers, and in those cases the window is short.

This post is for founders running a B2B product with a stack of SaaS tools behind it. It covers what the notice means, when to care, and a ten-minute routine so these emails stop piling up unread.

## What the notice actually is

[Article 28(2) of the GDPR](https://gdpr-info.eu/art-28-gdpr/) says a processor (your vendor) may not bring in another processor without your prior written authorisation, which can be specific or general. Almost every SaaS data processing agreement (DPA) uses general authorisation: you sign once, approving a published list of sub-processors, and the vendor promises to tell you about additions or replacements and give you the opportunity to object.

That is the email. It usually says something like "we are adding Company X for customer support tooling, effective in 30 days". Article 28(4) keeps your vendor fully liable to you for whatever its sub-processors do, so the notice is not the vendor dumping risk on you. It is the vendor keeping its side of the contract.

What "opportunity to object" gets you in practice depends on the DPA. Commentary on the ICO's draft guidance suggests your realistic remedy is often limited to ending the contract before the new sub-processor starts. Many DPAs say the same thing in plainer terms: object in writing within the notice period, the vendor tries to resolve it, and if it cannot, you can terminate the affected service. You rarely get a veto. You get an exit.

This is not legal advice. If a change looks like it breaks a commitment in a signed customer contract, a lawyer should read both documents.

## Why a founder should care at all

Two reasons, and neither is about the vendor.

### Your customers signed a DPA with you

If you sell to businesses, your customers are the controllers and you are their processor. Your own DPA almost certainly lists your sub-processors, and your vendors' sub-processors sit behind yours. When a vendor adds a sub-processor that touches your customers' data, you may owe your customers the same kind of notice you just received. Miss it and you are in breach of a contract you signed to close a deal.

### Your security questionnaire answers go stale

Enterprise buyers ask where data is stored and who can access it. If you told a customer "all data stays in the EU" and a vendor's new sub-processor sits in another region, that answer is now wrong. We cover how those answers get used in [the security questionnaire that stalls a deal](/post-security-questionnaire-deal).

## The four changes worth reading closely

In the room, maybe one notice in ten deserves more than a glance. These are the ones.

### A new country

A sub-processor outside the EEA (or outside the region you promised) means an international transfer. Check what transfer mechanism the vendor relies on and whether it changes anything you told customers about [where their data lives](/post-customer-data-location-diligence).

### An AI or model provider

A vendor adding an LLM provider for a new "assistant" feature is now the most common notice we see. Ask two questions: does customer content go to the model provider, and is it used for training or retained? A vendor that cannot answer clearly has made the decision for you.

### Anything that touches production data, not just account data

A new billing tool that sees your admin's email is minor. A new log or support platform that receives full customer records is not. Read what data category the notice names.

### A sub-processor your biggest customer has already banned

Some enterprise contracts name vendors or countries that are off-limits. If you have one of those, search it against every notice.

## A ten-minute routine

Most teams never set one up, so the notices land in a shared inbox and nobody reads them. Here is the routine we put in place for clients. It takes about ten minutes per notice and almost none for the routine ones.

1. **Route the notices to one owner.** Create a filter on "sub-processor" and send them to whoever owns your vendor list. One person, not a channel.
2. **Note the deadline the day it arrives.** Most notice periods we see run 10 to 30 days. Put the objection deadline in a calendar the same day.
3. **Run the four checks above.** Country, AI provider, production data, banned list. If all four are no, log it and stop.
4. **If any check is yes, ask the vendor in writing.** Ask what data the sub-processor receives, where, and whether you can opt out of the feature that needs it. Opting out of a feature is often easier than objecting to the sub-processor.
5. **Update your own sub-processor list and notify customers if your DPA requires it.** Keep the vendor's notice as your evidence.
6. **Log the decision.** One line in your [vendor inventory](/post-vendor-inventory-before-enterprise): date, vendor, change, decision.

### Illustrative example

This is a composite, not a single client. A 15-person HR-tech startup sells to mid-size European employers and promised EU-only processing in two enterprise contracts. Its helpdesk vendor sends a notice adding a US-based LLM provider for an AI reply feature, effective in 14 days. The founder ignores it. Three months later a customer's security review asks for the current sub-processor chain, the gap surfaces, and the renewal stalls for six weeks while lawyers trade emails.

The ten-minute version: the notice trips the country check and the AI check on day one. The founder asks the vendor whether the AI feature can be disabled at the account level. It can. The feature goes off, the founder notes it in the vendor log, and the EU-only promise stays true.

## What objecting looks like

If you do object, keep it specific and evidence-based. Name the sub-processor, the data category, and the commitment it conflicts with, and ask for one of three outcomes: an opt-out, a regional alternative, or confirmation that your data is excluded. A vague "we object" gets a vague answer.

If none of those is on offer and the vendor is critical, you are looking at a migration, which is a different decision with a cost. Start with how replaceable the vendor is; [one vendor can take your whole product down](/post-vendor-concentration-diligence) walks through that test.

## FAQ

### Do I have to respond to every sub-processor notice?

No. Under general authorisation, silence usually counts as acceptance. You only need to act when a change conflicts with your own commitments or your risk appetite.

### Can I stop my vendor from using the new sub-processor?

Usually not outright. Most DPAs give you the right to object and, if the vendor cannot resolve it, to terminate the affected service. Check your specific DPA.

### Do I need to tell my customers?

If your DPA with them lists your sub-processors or promises notice of changes, and the vendor's change affects their data, often yes. Read your own DPA template before you need it.

### Is this only a GDPR thing?

The notice mechanism comes from GDPR Article 28, and UK GDPR has the same structure. US state privacy laws and enterprise contracts often impose similar flow-down terms, so the routine is useful even if you have no EU customers.

If you want someone to set this up once alongside the rest of your vendor and security posture, [book a call](/book-a-call) and we will look at what your current DPAs actually commit you to.
