---
title: A customer will pay for a custom feature. How to price it
slug: price-a-custom-feature-for-a-customer
date: '2026-11-29T06:39:54.029Z'
category: Pricing the work
excerpt: >-
  The build is the smaller part of what custom work costs. How to price a paid
  custom feature, cover maintenance, and keep the code.
description: >-
  How to price a custom feature a customer will pay for: build fee plus buffer,
  a maintenance line, ownership terms, and when to say no.
author: The founder of Fraction
readTime: 6
draft: false
---

A large prospect says they will sign if you build one specific thing, and they are willing to pay for it. Your instinct is to quote what the engineering time will cost. That is the most common way founders underprice custom work, because the build is usually the smaller part of what the feature will cost you over its life.

The short answer: price a paid custom feature as a one-off development fee that covers the build plus a buffer, and attach an ongoing charge, or a decision that it becomes a product feature, to cover maintenance. Before quoting anything, decide whether the feature belongs in your product for everyone or only in this customer's account. That one decision changes the price more than anything else.

## First decide what you are building

Custom requests fall into three types, and each is priced differently.

### It belongs in the product

The customer is asking for something other customers will want soon. You were going to build it anyway; they are paying to move it up the roadmap. Here, a development fee is a bonus, not a cost recovery. You can charge less, and you should keep ownership and the right to give it to everyone.

### It is a configuration of something general

The customer needs a setting, an integration, or a variant that can be built as a general option and switched on for them. Build it so it can be switched on for others, charge for the build, and consider making it a paid add-on later.

### It only makes sense for this customer

A one-off report, a bespoke workflow, an integration with their in-house system. This is the expensive type, because you will maintain it for as long as they stay, and every future change to your product has to keep it working. The cost of that is covered in [the hidden cost of customer-specific code](/post-customer-specific-code).

## What goes into the price

### The build

Estimate engineering, design, product, and testing time at loaded cost, not salary. Then add a buffer. Custom work for a single customer comes with more meetings, more review rounds, and more surprises in their environment than internal work. A buffer of 30 to 50 percent is a reasonable rule of thumb for early teams; use your own history if you have costed past features.

### The opportunity cost

While the team builds this, it is not building the roadmap. If the feature delays something that would have helped all your customers, that has a cost, even if it never appears on an invoice. You do not need to charge it directly, but you should know it before deciding whether the deal is worth it.

### Maintenance for as long as they stay

Custom code breaks when you upgrade frameworks, change your data model, or when the customer changes their own systems. A rough planning figure many teams use is 15 to 25 percent of the original build cost per year in maintenance. That is a rule of thumb rather than a standard, but it is a sensible starting point.

## Three ways to charge for it

**One-off development fee only.** Simple, and right when the feature belongs in the product anyway. Wrong for customer-only work, because you will absorb the maintenance for years.

**Development fee plus a maintenance line.** A fee for the build and an annual charge added to the contract for keeping it working. Best for customer-only features. It also makes the true cost visible to the customer, which helps if they later ask for more.

**Higher subscription instead of a fee.** Fold the cost into a larger annual contract. This works when procurement prefers one number, but it hides the work, and the custom feature tends to be forgotten at renewal when discounts are negotiated.

## A worked example

This is an illustrative composite. A Series A company is asked by a prospect worth $80,000 a year for a custom export into the prospect's own data warehouse, in a format nobody else uses.

- Estimated build: 3 weeks of one senior engineer at $4,500 a week loaded, plus 1 week of QA and product time at $3,000. About $16,500.
- Buffer at 40 percent: about $6,600. Build price around $23,000.
- Maintenance at 20 percent a year: about $4,600 a year.

A sensible quote: a $23,000 development fee and a $5,000 annual maintenance line, with the company keeping the right to reuse the general parts. If the prospect pushes back on the fee, the founder can trade it down in exchange for permission to make the export a standard feature, which moves it from the expensive category to the cheap one.

## Contract terms that matter more than the price

- **Acceptance criteria.** Write down what "done" means in a short list the customer agrees to. Without it, custom work never ends.
- **Ownership.** Keep ownership of the code and the right to reuse it. Customers rarely need to own it; they need it to work.
- **Change requests.** Changes after acceptance are new work at a stated rate. This protects the team from scope creep dressed up as feedback.
- **What happens at renewal.** State that the maintenance charge continues for as long as the feature is used, and that it ends if the customer stops using it.
- **The deal itself.** Tie the development fee to a signed contract, not a promise. Building custom work for a prospect who has not signed is the most expensive version of all.

If the customer wants to test you before committing, a paid pilot is often cleaner than a custom build. I wrote about pricing those in [how to price an enterprise paid pilot](/post-price-an-enterprise-paid-pilot), and about onboarding fees in [should you charge an implementation fee](/post-should-you-charge-an-implementation-fee).

## When to say no

Say no, or ask for a much higher price, when the feature only makes sense for this customer, it touches the core of your data model, and the deal is not big enough to justify years of maintenance. A good test: if this customer left in two years, would you be glad the feature existed? If the answer is no, price it as if you will regret it.

If you have a request on the table and want a second opinion on the estimate, the structure, or whether to take the deal at all, [book a call](/book-a-call). If custom work is already piling up in your codebase, a [technical teardown](/teardown) will show you what it is costing.

## FAQ

### How much should I charge a customer for a custom feature?

Price the build at loaded cost plus a 30 to 50 percent buffer, then add an annual maintenance charge of roughly 15 to 25 percent of the build cost if the feature is only for that customer. If the feature belongs in your product anyway, you can charge less and keep the right to reuse it.

### Should the customer own the code they paid for?

Usually not. Keep ownership and grant them a licence to use it as part of your service. If they insist on ownership, the price should go up, because you lose the right to reuse the work.

### Is it better to fold custom work into the subscription?

It is simpler to sell, but it hides the cost, and the custom work is often forgotten when renewal discounts are negotiated. A separate maintenance line keeps the cost visible.

### Can a fractional CTO help scope a custom request?

Yes. Scoping custom work is one of the most common things founders bring to a fractional CTO, because the estimate, the architecture choice, and the contract terms all need to line up. You can see how that fits into an engagement on the [pricing page](/pricing).
