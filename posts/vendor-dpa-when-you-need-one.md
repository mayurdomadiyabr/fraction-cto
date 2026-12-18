---
title: Do you need a DPA with every vendor? Mostly no
slug: vendor-dpa-when-you-need-one
date: '2026-12-18T03:16:03.796Z'
category: Vendors
excerpt: >-
  A DPA governs how a vendor handles personal data for you. You need one with
  vendors that touch user data, not with every tool. What to read before you
  sign.
description: >-
  When a startup needs a Data Processing Agreement with a vendor, which vendors
  require one, and the clauses to check before signing.
author: The founder of Fraction
readTime: 5
draft: false
---

A founder forwarded me a sales email from a tool they use: "Please find our updated Data Processing Agreement attached for countersignature." They had no idea whether to sign it, whether they needed it, or what it committed them to. Then they asked the sharper question: do I need one of these with every vendor I use?

The short answer is no, and the reason matters. A Data Processing Agreement, or DPA, is a contract that governs how a vendor handles personal data on your behalf. You need one with a vendor when that vendor processes personal data of your users or customers and you are subject to a law like GDPR or CCPA. You do not need one with a vendor that never touches personal data, and you should not collect signed DPAs like trading cards to feel compliant.

## When a DPA is actually required

Think in terms of who holds whose personal data. You are the controller of your users' personal data. A vendor that processes that data for you, your email provider, your analytics tool, your customer support platform, your hosting provider, is a processor. The DPA is the contract between controller and processor, and it is required when personal data is in play and a privacy law applies to you.

So the test is simple. Does this vendor store, see, or handle personal data of real people on your behalf? If yes, you want a DPA. If the vendor only processes aggregate, anonymized, or your own internal non-personal data, you generally do not.

Examples that need one: your cloud host, because your database of users lives there. Your transactional email service, because it sends to real addresses. Your error-tracking tool, if stack traces can carry user data. Your CRM and support desk, because they are full of names and emails.

Examples that usually do not: a code-formatting tool, a design app with no customer data in it, an internal dashboard fed only by anonymized metrics. The line is personal data, not importance.

### You are already covered more often than you think

Most established SaaS vendors publish a standard DPA and list it at a predictable place, often a trust or legal page. Many incorporate it automatically into their terms, so you may already be covered without signing anything. Before you chase a vendor for a document, check their legal pages. If their DPA is incorporated by reference in the terms you accepted, you have it.

When a vendor sends you their own form to sign, that is normal. The common pattern is that the customer signs the vendor's form, or the vendor signs the customer's form; for a startup, signing the vendor's standard form is almost always fine and faster.

## What to read before you sign

A DPA is still a contract, so do not sign it blind. Four things are worth two minutes each.

- **Subprocessors.** The vendor will use other vendors underneath them, their own host, their own email sender. A good DPA lists them or links a current list, and commits the vendor to notify you before adding new ones. If a subprocessor changes, you want to know; I wrote separately about handling a [vendor subprocessor change notice](/post-vendor-subprocessor-change-notice) when it lands.
- **Breach notification.** How fast does the vendor tell you if they are breached? A concrete window, measured in hours or a small number of days, is what you want. Vague language here becomes your problem when a real incident hits.
- **Deletion and return.** When you leave, does the vendor delete your data, and on what timeline? You want a clear commitment, because your own promises to your users depend on it.
- **Data location and transfers.** Where is the data stored and moved? If you or your customers are in the EU, cross-border transfer language matters, and it is the part that has grown most complicated under recent rules.

None of this requires a lawyer for a standard vendor form at seed stage. It requires reading the four clauses and keeping a copy. For anything non-standard, or once a serious enterprise customer is involved, get counsel.

## The other direction: when your customer asks you

The reason founders suddenly care about DPAs is usually that a customer asked them for one. A larger buyer sends a security review, and somewhere in it is "provide your DPA" and "list your subprocessors." Now you are the processor, and you need your own DPA to hand over plus an accurate list of the vendors sitting underneath you.

This is where the two directions connect. The DPAs you hold with your vendors become the backbone of the subprocessor list you give your customer. If you have been signing and filing them as you go, answering the customer takes an afternoon. If you have not, it turns into a scramble. I covered the scramble in a post on building a [vendor inventory before an enterprise deal](/post-vendor-inventory-before-enterprise), and the specific question of what a buyer is really asking in [when an enterprise buyer asks what your AI vendor sees](/post-enterprise-buyer-ai-vendor-data).

## The fractional CTO read

Do not treat DPAs as a box-ticking exercise, and do not treat them as something only lawyers touch. Keep a simple spreadsheet of every vendor that handles personal data, whether you have a DPA with them, where it lives, and who their key subprocessors are. Update it when you add a tool. That one habit turns two separate fire drills, your own compliance and your customer's security review, into lookups.

The trap is the opposite of what founders fear. The risk is not that you failed to sign enough agreements. It is that you signed a stack of them, filed nothing, and cannot answer a basic question about who touches your users' data when a customer or a regulator asks. The document is cheap. The inventory is the asset. If you want help setting up a lightweight vendor and data map before your next enterprise conversation, you can [book a call](/book-a-call).

## FAQ

### Do I need a DPA with a vendor that does not touch personal data?
Generally no. A DPA governs the processing of personal data. If a vendor only handles anonymized or non-personal data, a DPA is not required, though some vendors include one by default anyway.

### The vendor sent me their own DPA to sign. Is that a problem?
No. Signing the vendor's standard form is the normal, faster path for a startup. Read the subprocessor, breach-notification, deletion, and data-transfer clauses, then sign and file it.

### What is the difference between a DPA and a privacy policy?
A privacy policy is your public statement to users about how you handle their data. A DPA is a private contract between you and a vendor about how they handle data on your behalf. You need both, for different reasons.

### My customer asked for my subprocessor list. Where does that come from?
From the vendors you use that process personal data, the same ones you hold DPAs with. Keep a running inventory so the list is a lookup, not a research project.
