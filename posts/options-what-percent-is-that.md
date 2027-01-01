---
title: Your engineer asks what percent their options are. Answer it
slug: options-what-percent-is-that
date: '2027-01-01T03:29:01.246Z'
category: Hiring
excerpt: >-
  A share count alone tells a candidate nothing. Which total to divide by, what
  to say about SAFEs, and a script for the offer call.
description: >-
  How to tell an engineer what percent of the company their options are: fully
  diluted shares, SAFEs, dilution, and a script.
author: The founder of Fraction
readTime: 7
draft: false
---

When an engineer asks what percent their options are, answer with three things: the number of options, the total share count you divided by, and the date of that count. Say "40,000 options out of 8 million fully diluted shares as of today, which is 0.5 percent, and it will shrink when we raise". If you only offer the share number, a careful candidate will assume you are hiding something, and a less careful one will find out later and feel misled.

The question is fair. A share count on its own carries no information. Ten thousand options may be a generous grant or a rounding error, and only you know which.

## Why "10,000 options" tells them nothing

A startup can choose almost any number of shares when it is formed. One company has 1 million and another has 100 million, and the two can be worth the same.

So consider two hypothetical offers:

| | Company A | Company B |
| --- | --- | --- |
| Options offered | 10,000 | 60,000 |
| Total shares | 1,000,000 | 20,000,000 |
| Ownership | 1.0 percent | 0.3 percent |

Company B's offer sounds six times larger. It is less than a third of the size. An engineer who has been burned once will ask for the second row. If you hesitate, you have told them something.

## Which total do you divide by?

This is where founders give wrong answers without meaning to. There are two common totals.

**Shares outstanding** are the shares that exist and are owned by someone today: the founders, perhaps an early investor.

**Fully diluted shares** add everything that could turn into shares: options already granted, usually the unissued part of the option pool, warrants, and, depending on who is counting, the notes and SAFEs that will convert at your next round.

The fully diluted number is bigger, so it gives a smaller percentage. It is also the more honest one to use. Here is how far apart they can be, again with invented figures:

- Founders hold 7,000,000 shares.
- The option pool holds 1,000,000, with most of it not granted yet.
- SAFEs are expected to convert into roughly 2,000,000 more.

An offer of 50,000 options is then:

- 0.71 percent of outstanding shares (50,000 of 7 million).
- 0.63 percent counting the pool (50,000 of 8 million).
- 0.50 percent counting the SAFEs as well (50,000 of 10 million).

All three can be defended as arithmetic. Only the last one tells the candidate what they are likely to own after the paper you have already sold turns into stock. If you quote the first and they later learn about the SAFEs, the explanation that "it was technically correct" will not repair much.

### If you have SAFEs, say so

You may not know exactly how SAFEs convert until the round is priced. You can still estimate. Post-money SAFEs make it easier: as [Y Combinator explains](https://www.ycombinator.com/documents), the ownership sold is the amount raised divided by the post-money cap. Raise $500,000 at a $5 million post-money cap and you have sold about 10 percent, before the new round's own dilution.

One sentence covers it: "We have SAFEs that will take around 10 percent at the next round, and I have included that in the number."

## What to have ready before the offer call

Write these down on one page. You should be able to answer all of them without calling your lawyer.

1. Number of options.
2. Fully diluted share count, its date, and what it includes.
3. The resulting percentage.
4. The current exercise price, or when it will be set.
5. Vesting: length, cliff, and start date.
6. How long they have to exercise if they leave. This one surprises people, so see [the 90-day exercise window](/post-option-exercise-window-engineer-leaves) before you answer.
7. Whether they can [exercise early](/post-early-exercise-83b-first-engineer).
8. When the board will approve the grant.

Item 4 deserves care. Do not promise a price you do not control. The exercise price has to be at least the fair market value when the option is granted, so if the board has not approved it, call it an expected price.

If you cannot produce item 2, stop and fix that first. Not knowing your own share count is a bigger problem than this hire, and the next investor will ask for the same number.

## What a percentage still does not tell them

A strong candidate will push one step further, and you should help them do it. Ownership is not value, for three reasons.

**It will shrink.** Each round issues new shares. If you sell 20 percent in the next round, a 0.50 percent holding becomes about 0.40 percent. This is normal, and it is not a loss if the company is worth more. Say it before they ask.

**Investors are usually paid first.** Preferred stock commonly has the right to get its money back before common stock receives anything. In a small sale, common stock can receive little or nothing. So 0.5 percent of a company sold for $20 million is not automatically $100,000.

**They pay to exercise.** The options have a cost: the exercise price times the number of options. Tax may come on top.

What you should not do is multiply the percentage by your last round's valuation and present that as the value of the offer. Investors paid that price for preferred stock with extra rights. Your engineer is getting an option on common stock. If you want to show a picture, show three outcomes: one where the company fails and the options are worth nothing, a modest sale, and a good one. Label them as examples.

## A short script

"We are offering you 50,000 options. Counting the option pool and the SAFEs we have sold, that is about half a percent of the company as of this week. It vests over four years with a one-year cliff. It will be diluted when we raise, like mine. I expect the price to be about 30 cents, but the board sets it when it approves the grant, which I plan for the 15th. It may well end up worth nothing. I would like you to take the job only if the salary works for you on its own."

That takes forty seconds. It answers most of what a good candidate would otherwise have to drag out of you.

## When you would rather not share the number

Some founders are told to keep the share count private. I think that is the wrong call for an early engineer. You are asking them to accept a lower salary in exchange for something you will not measure.

If you have a real reason, such as a round in progress, you can hold back the detail and still be useful: give the percentage, say what it includes, and offer the full count once it closes. What does not work is "we do not share that" with no explanation. The candidate has [public benchmarks to compare with](/post-first-engineer-equity-benchmark-carta), all of them in percentages, and will read silence as a low number.

Be ready for the answer to lead to a negotiation. Decide before the call how far you can move on equity and on cash. Our guide to [what to pay a first engineer](/post-first-engineer-compensation) covers the trade between the two.

## Make the offer letter match

Put the number of options in the letter, because that is what the board will approve. Be careful with the percentage. A letter that promises "0.5 percent of the company" leaves room for an argument about which total and which day. If you include it, state the share count and the date beside it, and have your lawyer read the sentence. Then make sure the grant really is approved. An offer letter alone [does not create the options](/post-promised-options-never-granted).

If you are making your first engineering offer and want someone to challenge the package before the candidate does, [book a call](/book-a-call). You can also read [how we price our own work](/pricing), stated in plain numbers for the same reason.

## Frequently asked questions

### Should I give the percentage based on outstanding or fully diluted shares?

Fully diluted, and say what you included. It gives the smaller number, which is the one that will still look honest in a year.

### What if the candidate does not ask?

Tell them anyway. Someone who did not know to ask in January will learn from a friend in June. Explaining it first costs you a minute.

### Will an engineer's percentage be protected when we raise?

Normally not. Options are diluted along with the founders' shares. Protection against dilution for an employee is unusual and creates problems with later investors, so do not offer it casually.

### How do I explain SAFEs without confusing them?

Call them investments that turn into shares at the next round. Give your best estimate of the percentage they will take, and say that it is an estimate.
