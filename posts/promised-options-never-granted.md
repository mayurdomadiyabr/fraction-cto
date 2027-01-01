---
title: You promised your engineer options. Nobody granted them
slug: promised-options-never-granted
date: '2027-01-01T03:29:00.884Z'
category: Hiring
excerpt: >-
  An offer letter is a promise, not a grant. How to check, why you cannot
  backdate it, and how to put it right with your engineer.
description: >-
  Options promised in an offer letter but never approved by the board: how to
  check, fix the grant, and handle the price gap.
author: The founder of Fraction
readTime: 7
draft: false
---

An option promised in an offer letter is not an option your engineer holds. In a typical US startup it exists only once the board has approved it, with the number of shares and the price fixed. If you never did that, the fix is to get a current valuation, approve the grant now at today's price, count vesting from the day they started, and tell the engineer plainly what happened. What you cannot do is write an old date on the paperwork.

This is an easy mistake to make. The offer letter says "subject to board approval", everyone signs, the engineer starts, and the approval step belongs to nobody. It tends to come out at the worst time: when the person resigns, or when an investor's lawyer asks for the board consents behind your cap table.

I am not a lawyer or a tax adviser. This is the map, so that your conversation with both takes an hour and not a week. It assumes a US corporation.

## Why the offer letter was not enough

Two sets of rules matter, and they point the same way.

**Company law.** Most venture-backed startups are Delaware corporations. Delaware's statute says options are issued [as set forth in a resolution of the board of directors](https://delcode.delaware.gov/title8/c001/sc05/index.html) (section 157). The board can delegate some of this, but somebody has to have acted. A founder's signature on an offer letter is usually not that act.

**Tax law.** The federal rule for deferred compensation defines when an option is granted: the date the company completes the corporate action that creates the right. It adds that the action [is not complete until the maximum number of shares and the minimum exercise price are fixed or determinable](https://www.law.cornell.edu/cfr/text/26/1.409A-1). An offer letter that says "we will recommend a grant of 40,000 options, at a price set by the board" has done neither part.

So the honest description of your engineer's position is this: they have a promise. The promise may have legal weight, but it is not equity, and it is not on your cap table.

## Check whether you have the problem

Give this twenty minutes today. For every person who was ever promised equity, including contractors and advisors, find five things:

1. The offer letter or agreement, with the number promised.
2. The board consent or minutes that approve that grant, by name and number.
3. The exercise price in that approval, and the valuation it relied on.
4. The date of that valuation compared with the date of approval.
5. A signed option agreement.

If item 2 is missing, there was probably no grant. If item 2 exists but item 5 does not, you have a paperwork gap, which is usually smaller. If item 4 shows a valuation more than twelve months older than the grant, or one from before a funding round, flag it for your lawyer.

Put it in a simple table. This is the same table a buyer or lead investor will ask for, and it supports the statements you will make in [the technical and company disclosures around a round](/post-technical-reps-and-warranties-raise).

## Why the date matters so much

An ordinary startup option stays outside the harsh part of the tax rules when its exercise price is at least the fair market value of the stock on the day it was granted. If the price is lower, the option can fall under section 409A. The engineer, not the company, then faces [an additional tax of 20 percent plus interest](https://www.law.cornell.edu/uscode/text/26/409A) on top of ordinary income tax.

That is why backdating is such a bad idea. It looks kind: you promised the grant in March, so you write March on it and use March's price. In fact you have created an option priced below its real grant-date value, and a document that says something untrue. You have moved a mistake of yours into your engineer's tax return.

To set the price properly, most startups use an independent valuation. The regulation treats one as presumed reasonable if it is dated [no more than twelve months before the grant](https://www.law.cornell.edu/cfr/text/26/1.409A-1). That protection falls away if something material has happened since, such as a new round. So if you raised money between the promise and today, you almost certainly need a fresh valuation first.

## What the delay cost your engineer

Here is a hypothetical example. You promised 40,000 options when the common stock was worth $0.25 a share. Nine months and one seed round later, a new valuation says $0.90.

| | If granted on time | If granted today |
| --- | --- | --- |
| Options | 40,000 | 40,000 |
| Exercise price | $0.25 | $0.90 |
| Total cost to exercise | $10,000 | $36,000 |

The engineer is $26,000 worse off, and did nothing wrong. They will work this out, because good engineers can multiply. It is far better that you bring the number to them.

The gap also grows with every good thing that happens to the company. That is the whole argument for doing this in January and not after the next round.

## How to put it right

### 1. Stop and call the lawyer before you email anyone

A short call settles the route. Ask about the wording of the original promise, the state the engineer works in, and whether the stock plan has enough shares left.

### 2. Get the valuation

If yours is stale, order a new one. Until it is done, do not approve anything.

### 3. Approve the grant, with vesting from the start date

The grant date has to be real. The vesting start date can normally be earlier. So an engineer who joined in March can receive a grant today and still be credited with every month since March. This gives back the time, though not the price.

### 4. Decide how to treat the price gap

There is no perfect repair, so choose one openly:

- **More options.** A larger grant can offset part of the higher price. It uses up pool, and it needs the same approval.
- **Cash.** A bonus, now or spread over time. It is simple, taxable, and comes out of runway.
- **Nothing, explained.** Reasonable if the price barely moved. Not reasonable if it tripled.

Have the tax adviser look at any cash payment tied to the option price, since linking the two can create its own problem.

### 5. Tell them, with the numbers

Something like: "When you joined I promised you 40,000 options. I have found that the board never approved them, so you do not hold them yet. That was my job and I missed it. The board is approving them this week, with vesting from your first day. The price is higher than it would have been, and here is what we are doing about that."

Do not wait for a perfect plan before the first conversation. Do wait until you know the facts. An engineer who hears it from you will usually be annoyed. One who finds out [while exercising options on the way out](/post-option-exercise-window-engineer-leaves) may reasonably decide you hid it.

## If they have already left

This case needs the lawyer before anything else. A former engineer who was promised options, worked past the point where some would have vested, and was never granted any may have a claim for the value. What it is worth depends on the wording, the state and the facts. Silence does not improve your position, and a priced round will bring it out anyway. Investors do [call former engineers](/post-investors-call-former-engineers).

## Keep it from happening again

The mistake comes from a missing owner, so the fix is a habit:

- **One line in the hiring checklist:** "Grant approved, date, by whom." The hire is not finished until it is filled in.
- **Approve grants on a rhythm.** Every month or quarter, batch everyone who joined. A written consent from a small board takes a few minutes.
- **Say it correctly in the offer.** "We will recommend to the board a grant of X options at its next approval, expected by this date."
- **Check before every round.** New price, new valuation. Approve outstanding promises before the round changes the value, if the timing is honest and your lawyer agrees.

If your engineers report to a part-time technical leader, put the equity line in the hiring process they run, and keep the approval itself with you. That split is part of [how an engagement with us works](/how-it-works). If you would like a second pair of eyes on a first engineering hire before the offer goes out, [book a call](/book-a-call).

## Frequently asked questions

### Does a signed offer letter count as an option grant?

Usually not. Most offer letters promise to recommend a grant. The grant happens when the board, or someone it has properly authorized, approves the number of shares and the price.

### Can we backdate the option to the start date?

No. The grant date must be the date the company really acted. The vesting start date can normally be set to the first day of work, which is the legitimate way to give credit for time served.

### Do we need a new valuation if ours is ten months old?

Possibly. Twelve months is the outer limit for the presumption, but it does not hold if something material has changed. A new funding round is the clearest example.

### Is it a problem for a fundraise?

It is a common kind of clean-up item, and much easier when you found it first. Unrecorded promises mean the cap table is wrong, so expect to fix them before closing.
