---
title: Customers want dashboards in your app. Build them or embed BI?
slug: customer-dashboards-build-or-embed
date: '2026-12-02T03:00:58.712Z'
category: Decisions
excerpt: >-
  Start with a few fixed charts and a CSV export. Embed a BI tool only when
  customers need analysis you cannot predict.
description: >-
  Customers ask for in-app dashboards. When to build fixed charts, when to embed
  a BI tool, when an export is enough, and the database risk.
author: The founder of Fraction
readTime: 5
draft: false
---

Sooner or later a customer asks for "a dashboard". They want charts of their own usage, results or spend inside your product, and sometimes they want to filter it, export it and send it to their boss. Your team now has a choice: build charts into the app, embed a business-intelligence tool, or hand customers their data and let them chart it.

The short answer: start with a small set of fixed charts you build yourself, plus a CSV export. Embed a BI tool only when customers need to slice data in ways you cannot predict and you have enough of them to justify the licence. Do not let the dashboard project become an excuse to build a data warehouse you do not need yet.

## What the customer is actually asking for

"Dashboard" hides at least four different requests. Find out which one before anyone estimates.

| Request | What it means | Typical effort |
|---|---|---|
| Proof of value | Three to five numbers that show the product is working | Low |
| Operational view | Lists and counts they check daily to do their job | Low to medium |
| Self-serve analysis | Filters, breakdowns, date ranges they choose | Medium to high |
| Data in their own tools | Export or feed into their warehouse or BI | Low to medium |

Ask the customer who looks at it, how often, and what decision they make after. A head of operations checking yesterday's numbers every morning needs a fast operational view. A finance team doing a quarterly review wants an export. Only the third row truly needs a flexible analytics tool.

## The three options

### Build fixed charts into the product

Pick the handful of numbers that prove your product's value and chart them with a standard charting library. You control the design, the speed and the security. This is the right first move for most early teams.

The trap is scope creep. The first chart is easy. Then come filters, date ranges, comparisons, drill-downs and scheduled email reports, and you have built a worse BI tool. Set a rule up front: fixed charts only, and any request for a new chart needs a customer behind it.

### Embed a BI tool

Several BI and embedded-analytics products let you place their dashboards inside your app, filtered to the logged-in customer. You get flexible filtering and exports without building them.

What you pay for:

- **Licences.** Often by viewer, by customer or by usage, which can grow faster than your revenue if you have many small accounts.
- **Security setup.** Every embedded query must be scoped to one customer. Get this wrong and one customer sees another's data. Treat it as seriously as the isolation in your main database, which we covered in [what keeps customer data apart](/post-tenant-isolation-by-memory).
- **Look and speed.** Embedded tools rarely match your design exactly, and slow queries on your production database will slow your app.

### Export and let them chart it

A clean CSV export, or a scheduled data feed for larger customers, solves more dashboard requests than teams expect. Many buyers already have their own BI tool and would rather combine your data with everything else. This is cheap to build and easy to maintain.

## The database question underneath

Charts read data, and where that data comes from matters more than which chart library you pick.

For a small number of fixed charts, querying your main database with sensible indexes or a nightly summary table is usually fine. Once customers run their own filters across months of data, those queries start to compete with your product for the same database. That is the point to think about a read replica or a separate analytics store, not before. We cover that threshold in [do you need a data warehouse yet](/post-do-you-need-a-data-warehouse-yet).

Keep this separate from internal analytics. What your team uses to understand product usage is a different decision, covered in [product analytics: build or buy](/post-build-product-analytics-or-buy). Customer-facing reporting has stricter needs: per-customer security, speed, and numbers that must match invoices.

## How to decide

1. **Name the request.** Proof of value, operational, self-serve, or export.
2. **Count the asks.** One loud customer is a conversation. Five customers asking for the same view is a feature.
3. **Start fixed plus export.** It covers the first two rows and the fourth.
4. **Embed when the asks become unpredictable.** If every new customer wants a different breakdown, a flexible tool beats a growing backlog of custom charts.
5. **Agree the numbers.** Whatever you show must match what you bill. Pick one definition per metric and write it down.

### A worked example

This is an illustrative composite of a pattern we see.

A seed-stage logistics software company had three enterprise customers asking for dashboards. The CTO priced an embedded BI tool and a data pipeline at roughly two months of work plus a yearly licence.

We spoke to the three customers. Two wanted on-time delivery rate and exception counts for the last 30 days, checked every morning. One wanted a monthly export for its own BI team. The team shipped four fixed charts, a summary table refreshed hourly, and a CSV export in under three weeks. A year later, with fifteen customers, requests for custom breakdowns started to stack up, and the embed decision came back with real demand behind it. That is the right order.

## Mistakes we see

- **Building the warehouse first.** A pipeline, a warehouse and dbt models before a single customer has used a chart.
- **Numbers that disagree.** The dashboard says 1,204 deliveries, the invoice says 1,198, and now your support team is doing reconciliation. We wrote about that in [three dashboards, three numbers](/post-three-dashboards-three-numbers).
- **Running heavy reports on production.** One customer's year-long export slows the app for everyone.

If a dashboard request is turning into a roadmap fight, that is a good thing to settle in a [technical teardown](/teardown), or [book a call](/book-a-call) and bring the customer requests.

## FAQ

### Should we build customer dashboards ourselves or embed a BI tool?

Build a few fixed charts and an export first. Embed a BI tool when many customers need flexible analysis you cannot predict and the licence cost fits your pricing.

### Is it safe to run dashboard queries on our main database?

For a few fixed, indexed charts, usually yes. When customers run open-ended queries over long date ranges, move them to a replica or a separate analytics store.

### What is the biggest risk with embedded analytics?

Showing one customer another customer's data. Every embedded query must be scoped to the logged-in customer, and that setup needs to be tested like any other security control.

### Is a CSV export really enough?

Often, for customers with their own BI tools or monthly reporting. It is cheap to build and covers a surprising share of dashboard requests.
