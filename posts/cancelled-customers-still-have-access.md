---
title: Cancelled customers can still use your paid product
slug: cancelled-customers-still-have-access
date: '2026-12-29T02:43:22.060Z'
category: Pattern recognition
excerpt: >-
  Your app keeps its own copy of who has paid, and it drifts from billing. How
  to find free riders, set the rules, and keep the two lists matched.
description: >-
  Why cancelled customers keep access to a SaaS product, how to find them in an
  afternoon, and the three changes that stop it happening again.
author: The founder of Fraction
readTime: 7
draft: false
---

Customers who cancelled but can still log in and use the paid product usually mean one thing: your app stores its own copy of "is this customer paid?", and that copy stopped matching your billing system. To fix it, compare the two lists today, decide what each billing status should allow, and then run the same comparison automatically every night so the gap cannot reopen quietly.

It is a common pattern because it is silent. A customer who paid and got locked out writes to you within the hour. A customer who stopped paying and kept access has no reason to say anything.

## How to check in an afternoon

You do not need to read code for this. Ask your engineer for two exports:

1. Every account your app currently treats as paid, with the plan it thinks they are on.
2. Every subscription in your billing system, with its status and plan.

Match them on the billing customer ID, not on email, because people change emails and pay with a different one. Then sort the mismatches into four piles:

- **Paid in the app, cancelled in billing.** Free access. This is the pile you came for.
- **Paid in the app, no billing record at all.** Usually old trials, demo accounts, friends, and deals someone set up by hand. Some are legitimate. All of them need a name next to them.
- **Active in billing, not paid in the app.** People paying for something they cannot use. Fix these first, today.
- **Paid in both, but on different plans.** Someone downgraded and kept the bigger plan, or upgraded and never got it.

The size of the first pile matters less than whether anybody can explain it.

## Where the gap comes from

### Access was switched on by an event, and the "off" event was never built

The purchase flow gets tested before launch because without it there is no revenue. The cancellation flow gets a ticket. A typical early version listens for "payment succeeded" and sets the account to paid. Nothing listens for the subscription ending, so nothing ever sets it back.

### Cancelled does not mean ended

Many products let a customer cancel now and keep access until the period they paid for runs out. That is fair, and it means there are two moments: the day they asked and the day it stops. If the code handles the first and ignores the second, access either ends too early, which makes people angry, or never.

### The failed card nobody planned for

A card that expires is not a cancellation. In Stripe, a renewal that fails moves the subscription to `past_due`, and what happens after the retries run out depends on your own dashboard settings: it can become `canceled`, become `unpaid`, or simply stay `past_due`. Stripe's [subscription webhook guide](https://docs.stripe.com/billing/subscriptions/webhooks) tells you to revoke access on `canceled` or `unpaid`. If your settings leave subscriptions in `past_due` and your code only reacts to `canceled`, that customer can stay on the product indefinitely without paying.

The same guide mentions a quieter case. If Stripe cannot finalize an invoice, for example because a tax address is missing, the subscription stays active while no money is collected. Your app and your billing system agree with each other, and both are wrong about revenue.

### Someone changed it by hand

Support extended a trial as a favor. Sales promised a month free. An engineer set a flag directly in the database to unblock a demo. Each was reasonable, and none had an end date.

### An event was missed

Webhooks can fail while your server is down or a deploy is broken. Stripe says it retries for up to three days in live mode, which covers a bad afternoon and does not cover an endpoint that has been returning errors since a change last month. The opposite problem, the same event handled twice, is covered in [the webhook that arrived twice](/post-webhook-arrived-twice).

## Decide the rules before you change the code

This part belongs to you, not your engineer. Write one line for each status:

- **Trial:** what they get, and what happens on the last day if no card was added.
- **Active:** the plan they pay for, nothing more.
- **Payment failed, still retrying:** I would keep access on and show a clear banner. Most of these people want to pay you.
- **Retries exhausted:** a set number of days, then restricted.
- **Cancelled, period not over:** full access until the end date.
- **Ended:** no paid features, but they can still log in, see their data, and restart.

That last line matters. "Remove access" should not mean "delete the account" or "lock them out of their own records." A customer who can log in and see everything they built is one click from returning. Customers may also have a legal or contractual right to their data after they leave, so check your terms and see [building data export before you are asked](/post-customer-data-export-build-before-asked).

## The fix that lasts

Three changes, in this order.

**One place answers the question.** Every screen and API call should ask the same function whether an account has a feature. If the check is copied into thirty places, one of them will be wrong. It is worth finding out whether your billing provider already does this: Stripe, for instance, has an [entitlements feature](https://docs.stripe.com/billing/entitlements) that tells your app when to grant or remove access to a feature based on the subscription.

**Store the end date, not just a yes.** An account that is "paid until 14 March" fails safely. If every later event goes missing, access still stops. An account marked "paid: true" stays that way until something remembers to change it. Stripe's guide describes this approach too: keep an expiry date for each customer, and extend it when an invoice is paid and the subscription is confirmed active. Leave a short buffer after the date so a slow renewal does not lock out a paying customer.

**Compare every night.** A small job pulls the billing list, compares it with the app, and sends the differences to a channel a person reads. This is the part teams skip and the part that keeps the problem from coming back, because it catches causes you have not thought of. Do not let the job fix things automatically at first. Read the mismatches for a couple of weeks, then automate the kinds that are always the same.

For the hand-made exceptions, give each one an owner, a reason, and an expiry date. A free account with a date on it is a decision. One without is a leak.

## What to do about the people already in the pile

Do not switch everybody off tonight. Some will be mistakes in your data, and a few will be people a cofounder promised something to.

1. Remove the ones you can explain: staff, demos, agreed deals.
2. Check whether the rest are still using the product. An account nobody has opened in months can simply be moved to the correct state.
3. Write to the active ones. Say plainly that their subscription ended on a given date, that access stayed on because of an error on your side, and that it will stop on a date a week or two away unless they restart.

I would not send a bill for the past months. You left the door open, they did not agree to be charged, and in many places you would have no clear right to collect. Ask a lawyer if the amount is large. Several of the people in this group are the easiest sales you will have this month: they cancelled and kept coming back.

## Why it is worth doing before a raise

If your user count includes people who stopped paying, your "active customers" number and your revenue will not agree. Investors compare those. It is a small version of [the metrics an investor will rebuild](/post-investors-rebuild-your-metrics), and it looks much better as a job you run nightly than as a surprise in week two. The mirror image, customers who pay but use more than they pay for, is covered in [finding unbilled usage before investors do](/post-unbilled-usage-before-raise).

If you run the comparison and cannot explain the mismatches, the access logic is probably spread across the code. A [technical teardown](/teardown) will map it, or you can [book a call](/book-a-call) and talk through the two lists.

## FAQ

### Should a customer lose access the moment a payment fails?

Usually not. Cards expire and banks decline payments for ordinary reasons. Keep access on while retries run, tell the customer clearly, and restrict the account after a fixed number of days.

### Is it better to ask the billing provider on every page load?

No. That makes your app slow and ties your uptime to theirs. Keep a local copy with an expiry date, update it from billing events, and check it nightly.

### Who should own the nightly report?

Someone who can answer "do we have a deal with this customer?" At most early companies that is a founder or whoever runs support, with an engineer on hand for the causes.
