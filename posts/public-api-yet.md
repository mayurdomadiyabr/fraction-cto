---
title: Customers keep asking for an API. Do you need one yet?
slug: public-api-yet
date: '2026-11-30T02:37:08.666Z'
category: Knowing when
excerpt: >-
  Most API requests are really exports, webhooks or integrations. Here is when a
  public API is worth the long-term commitment.
description: >-
  How to tell whether customers need a public API or a cheaper export, webhook
  or integration, and how to ship a small API without regret.
author: The founder of Fraction
readTime: 6
draft: false
---

Three customers asked for "an API" this quarter, and your head of sales has started saying "it is on the roadmap" on every call. Your engineers are split. One wants to expose the internal endpoints with a key and be done in a week. The other says a real public API is a product in its own right and will take a quarter.

The short answer: you need a public API when customers are trying to do a small number of specific things programmatically and losing deals or churning because they cannot. Before that, exports, webhooks and an integration platform usually cover the real need at a fraction of the cost. A public API is a long-term promise, so the moment you ship one you are committing to keep it stable for years.

## What customers usually mean by "an API"

When a customer asks for an API, they almost never want a general-purpose interface to your whole product. They want one of four things:

1. **Get their data out** into a spreadsheet, warehouse or BI tool on a schedule.
2. **Be told when something happens**, such as a new order, a status change or a signed document.
3. **Connect you to another tool** they already use, like their CRM or helpdesk.
4. **Automate a specific action**, such as creating records in bulk from their own system.

Ask which one. In our experience most requests are the first three, and each has a cheaper answer than a public API.

## The cheaper answers, and when they run out

### Data out: exports first

A scheduled CSV export, or a nightly push to a storage bucket, handles a surprising share of "we need an API" requests. Many customers really want their data in their warehouse. If you have already thought about [building a full customer data export](/post-customer-data-export-build-before-asked), you are halfway there.

This runs out when customers need data more often than daily, or need to filter it in ways your export does not support.

### Being told: webhooks

Webhooks push events to a URL the customer controls. They are a narrower commitment than a full API because you only promise the shape of the events you send. The trade-offs of building delivery yourself are covered in [build outbound webhooks yourself, or buy delivery](/post-build-webhooks-or-buy).

This runs out when customers need to act on the event by calling back into your product.

### Connecting tools: an integration platform

A Zapier or Make integration lets non-technical customers connect you to thousands of tools. It often needs a small API underneath, but a private, narrow one you control. See [Zapier first, or build native integrations](/post-zapier-or-native-integrations).

This runs out when the integration is core to how your largest customers use you and they need reliability and depth the platform cannot give.

## Signs you need a real public API now

- **Deals are being lost on it.** Not mentioned, lost. Ask sales for the names and the revenue. Two lost enterprise deals is a signal; ten mentions in demos is not.
- **Customers are scraping you.** If people are automating your UI with browser scripts, they have a real need and you have a fragile, unsupported integration you will break without knowing.
- **Partners want to build on you.** A partner or marketplace listing that requires an API is a distribution channel, not just a feature.
- **Your largest customers have engineering teams** who want to embed your product into their workflows.

If none of those is true, the API can wait a quarter while you do exports and webhooks well.

## What shipping a public API actually commits you to

The engineer who says "a week" is right about the first version and wrong about the cost. The real cost is everything after.

### Stability

Once customers build on an endpoint, changing its behaviour breaks their systems, not yours. You need a versioning approach from day one. You will see how serious large vendors are about this whenever one of them retires an old API version with months of notice, as in [LaunchDarkly retiring its old API versions](/post-launchdarkly-api-versions-retire). You will be on the other side of that notice.

### Authentication and limits

Keys per customer, scopes so a key cannot do everything, rotation, and rate limits so one customer's script cannot take you down. The rate limiting work is the same as in [do you need rate limiting yet](/post-api-rate-limiting-yet), but now it is customer-facing and has to be documented.

### Documentation and support

An undocumented API is a support queue. Every endpoint needs a reference, examples and error codes that mean something. Someone has to answer developer questions, and those questions are slower to answer than normal support.

### Design choices you cannot easily reverse

Naming, pagination, error formats and how you expose IDs are hard to change later. The REST or GraphQL decision matters less than being consistent; see [REST or GraphQL for your first API](/post-rest-or-graphql-first-api).

As a rule of thumb, budget the first version at two to four weeks of senior engineering for a small, well-scoped API, then roughly 10 to 20 percent of one engineer's time ongoing for support, docs and evolution. That is a planning range, not a quote, and it grows with the surface area.

## How to ship a small one without regret

If you decide you need it, keep the first version narrow.

1. **Pick the three to five endpoints** that cover the lost deals. Not the whole product.
2. **Version from day one**, in the URL or a header. It costs nothing now and saves a painful migration later.
3. **Use the API yourself.** If your own integrations or front end use the same endpoints, you will find the problems before customers do.
4. **Label it.** Call it beta, publish what you will and will not change, and give a notice period for breaking changes. Customers accept limits they were told about.
5. **Log usage per key** so you know which endpoints matter and who will be affected by any change.

## A worked example

This is an illustrative composite. A seed-stage B2B scheduling product had seven customers asking for an API. On inspection, four wanted bookings in their data warehouse, two wanted to know when a booking was cancelled, and one wanted to create bookings from its own system.

The team shipped a nightly export and two webhooks in about a week and a half. Six of the seven were satisfied. The seventh was the largest account, so they built a single versioned endpoint for creating bookings, documented it, and labelled it beta. Total effort was under a month, and they avoided committing to a full API they would have had to support for years.

## FAQ

### Can we just expose our internal API with a key?

You can, but every internal change then becomes a potential breaking change for customers. If you do it, put a thin, versioned layer in front so internal endpoints can change freely.

### Should the public API be free?

Usually yes at first, included in higher plans. Charging separately makes sense once usage is heavy or the API is the product. Rate limits per plan are the simplest lever.

### REST or GraphQL for a public API?

REST is easier for most customers to use and cache. GraphQL suits customers with complex read patterns. Pick one and be consistent; the bigger risk is an inconsistent design.

### How much notice should we give before breaking changes?

There is no standard, but many vendors give several months. Pick a number, publish it, and stick to it. Trust is the asset you are protecting.

## What to do this week

Ask sales for every API request this year, with the customer, the revenue and what they actually wanted to do. Sort them into data out, being told, connecting tools and automating actions. That list tells you whether you need an export, a webhook, an integration or an API.

If the list says API and you want a second opinion on scope before your team commits, a [technical teardown](/teardown) is a good way to get it, and you can [book a call](/book-a-call) to walk through the request list together.
