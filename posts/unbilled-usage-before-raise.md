---
title: Customers using more than they pay for? Find it before investors do
slug: unbilled-usage-before-raise
date: '2026-12-05T02:59:48.494Z'
category: Fundraising
excerpt: >-
  Seat limits never enforced, overrides that never expire: how to reconcile
  product usage against billing before a raise.
description: >-
  A one-week reconciliation of product entitlements against billing before you
  raise, and why unbilled usage worries investors.
author: The founder of Fraction
readTime: 6
draft: false
---

Here is a diligence finding I have seen more than once: the product gives customers more than they pay for, and nobody noticed. A customer on the 10-seat plan has 37 active users. An account on the starter tier has had the enterprise export feature turned on since a sales demo. Usage overages exist in the pricing page and nowhere in the code. The billing system is correct about what it was told. It was simply never told.

The direct answer: before you raise, compare what each customer is actually using against what they are actually paying for. It takes a few days for a typical early-stage SaaS company. It often finds revenue you are already entitled to, and it removes a finding that otherwise makes investors question every other number you show them.

This is different from metrics drift, where your dashboards disagree with your billing data. I wrote about that in [investors will rebuild your metrics](/post-investors-rebuild-your-metrics). Here the billing data is internally consistent. The gap is between billing and the product.

## Why the product and billing drift apart

In most early-stage companies, three things decide what a customer can do: a plan in the billing system, a set of flags or limits in your own database, and whatever the sales team promised. Nothing forces them to agree. Over two or three years they drift for predictable reasons.

### Limits that were never enforced

The pricing page says 10 seats or 5,000 API calls a month. The code has a constant somewhere, or a comment saying "enforce later". Enforcement was postponed because it created friction for early customers, then forgotten. Customers grow past the limit and nothing happens.

### Manual overrides that never expire

A salesperson unlocks a feature for a trial or a demo. Support raises a limit for a customer having a busy month. An engineer flips a flag in the database to unblock someone at 11pm. None of it has an end date, and none of it is reflected in billing.

### Plan changes that only touched one system

A customer downgrades in the billing portal, but the webhook that should reduce their entitlements failed silently, so they keep the old features. Or the reverse: an upgrade is handled by hand in the product and never invoiced.

### Grandfathered plans with no record

You changed pricing twice. Early customers kept old terms, which is fine, but the old terms live in someone's memory and an email thread, not in a field anyone can query.

### Metered usage that is not metered

Usage-based components are the most fragile. If the product does not count the billable unit reliably, or counts it but never sends it to billing, the overage line on your pricing page is decoration. Vendor surveys suggest leakage tends to be higher for usage-based models than flat-rate ones; I treat their exact percentages as directional, but the pattern matches what I see.

## Why investors care more than the dollar amount suggests

The unbilled amount is often modest. What concerns a careful investor is what it implies.

**Revenue quality.** If entitlements and billing disagree, the recurring revenue figure may not reflect what customers will pay when you start enforcing. Some will pay. Some will churn rather than pay. Your forecast should say which.

**Expansion story.** Many founders pitch net revenue retention and seat expansion. If customers are already over their limits for free, that expansion has partly happened and was given away. Fixing it is a real lever, but the investor will want to see it priced.

**Operational control.** A company that cannot say what each customer is entitled to will struggle with enterprise contracts, audits and a future acquisition. It reads as a symptom, which is why it shows up in [diligence red flags](/post-diligence-red-flags) conversations.

## A reconciliation you can run in a week

This is the process I run with clients. It assumes one engineer and one person who understands the commercial side.

1. **Write down the entitlement model.** For each plan, list every limit and gated feature: seats, usage units, projects, storage, features. Include grandfathered plans. This document alone usually reveals inconsistencies.
2. **Export actual state per customer.** From the product database: active users, usage counts for the last 90 days, enabled features and any override flags with who set them and when, if that is recorded.
3. **Export billed state per customer.** From your billing system: current plan, quantity, add-ons, discounts and contract terms. Pull signed order forms for any customer with custom terms.
4. **Join them and flag differences.** Customers over a limit, features enabled above their plan, overrides with no matching contract, and the reverse case of paying for more than they use.
5. **Classify each difference.** Intentional and documented (a negotiated concession), intentional and undocumented (write it down), or accidental (needs a decision).
6. **Decide policy before touching customers.** For accidental overages, decide whether you will grandfather, true up at renewal, or start enforcing with notice. This is a commercial decision, not an engineering one.
7. **Fix the pipe.** Enforce limits in code, give every override an expiry and an owner, and make plan changes flow one way from billing into entitlements. If you are still deciding how much billing logic to own, see [build billing or use Stripe](/post-build-billing-or-use-stripe).

Then present the result honestly in the data room: what you found, what you decided, and the expected revenue effect, including any churn risk from enforcement.

## A worked example

An illustrative composite. A Series A candidate sells a B2B workflow tool with per-seat pricing and an API add-on. Recurring revenue is around $1.4M. The reconciliation takes six working days.

It finds that 31 of about 180 customers have more active users than paid seats, mostly by one to five seats, and four by more than double. Eleven accounts have the API add-on enabled without paying for it, nine of them from sales demos over the past two years. Seat limits were never enforced because an early engineer worried about blocking logins.

The founders decide to true up seat counts at each customer's next renewal with a 60-day notice, keep three of the API accounts as documented concessions for strategic customers, and convert the rest to paid or remove access. They model a modest increase in recurring revenue if most accounts accept, and a small amount of churn risk from the four heavily over-limit customers.

In diligence, they present the reconciliation proactively. The investor's question changes from "are your numbers right?" to "how fast can you capture the expansion?", which is a much better conversation to be in.

## FAQ

### Will enforcing limits annoy customers right before we raise?

It can, which is why the policy step matters. Notice periods, true-ups at renewal and grandfathering for small differences keep it calm. Do not flip enforcement on the week before a pitch.

### Is this worth doing if we are pre-revenue or have ten customers?

With ten customers, do it in an afternoon and build the enforcement properly now. It is far cheaper to design entitlements correctly early than to reconcile 500 accounts later.

### Who should own entitlements long term?

One source of truth, owned by engineering, fed by billing. Sales and support can request overrides, but every override should be recorded with an expiry. A fractional CTO can set this up in a few weeks; see our [pricing](/pricing) for how that kind of scoped work is structured.

### Can you run the reconciliation for us?

Yes. It is a common part of preparing for a raise. [Book a call](/book-a-call) and we will tell you whether it is worth doing before your timeline.
