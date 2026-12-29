---
title: Two customers booked the same slot. Your database let them
slug: two-customers-booked-the-same-slot
date: '2026-12-29T02:43:22.390Z'
category: Pattern recognition
excerpt: >-
  Double bookings and oversold stock come from one gap in the code. What closes
  it, what only hides it, and the decision that belongs to you.
description: >-
  Why double bookings and overselling happen, which fixes only hide the problem,
  and how to make the database refuse the second order.
author: The founder of Fraction
readTime: 6
draft: false
---

When two customers buy the last item or book the same slot, the cause is almost always the same: your code checked that it was free, then saved the order as a separate step, and a second customer slipped in between. A faster server will not fix it. The database has to refuse the second one, with a rule it enforces itself. That is often a small change, and it matters most on your busiest day.

The bug is called a race condition. It is awkward for a founder because nobody can reproduce it. Your engineer clicks through the booking flow, it works, and the ticket is closed as a one-off.

## What is actually happening

Picture a salon with one 3pm slot left and two people looking at it.

1. Priya's request asks the database: is 3pm free? Yes.
2. Tom's request asks the same thing a fraction of a second later. Also yes, because Priya's booking is not saved yet.
3. Priya's booking is saved.
4. Tom's booking is saved.

Each step is correct on its own. The mistake is assuming nothing can happen between the question and the answer being used. With ten users, nothing does. After a newsletter goes out, or when tickets open at noon, many people do the same thing in the same second and the gap gets hit.

The same shape appears in places that do not look like booking:

- A discount code limited to 100 uses that was used 107 times.
- A credit balance that went below zero because two requests spent it together.
- Two people claiming the same username or invite.
- A customer who double-clicked "Pay" and has two orders.
- Two support agents who both approved the same refund.

If your product has a limit of any kind, there is a version of this for you.

## Fixes that look right and are not

**Check again just before saving.** This makes the gap smaller. It does not close it. The bug becomes rarer and harder to find, which is arguably worse.

**Disable the button after one click.** Do this anyway, because it helps with double-clicks. It does nothing about two different people, two browser tabs, or a direct call to your API.

**Add a lock inside the application.** This works while you have exactly one copy of the app running. The day you add a second server, each has its own lock and neither knows about the other. It is the same trap as [scheduled jobs that ran twice](/post-second-server-jobs-ran-twice).

**Move to a bigger server.** Requests finish faster, so the gap is shorter. You have paid to make the bug less frequent.

## Fixes that work

All of the real fixes move the decision into the database, which is the one place every request passes through. Your engineer will know these. What helps is knowing which one fits your product.

### One of a kind: a unique rule

For a numbered seat, a username, or one booking per slot, tell the database that the combination must be unique. When the second request arrives, the save fails, and the app shows "sorry, that has just gone." There is no gap, because checking and saving are the same action.

### Time ranges that must not overlap

Rentals, rooms, and appointments of different lengths need more than uniqueness, since 2:00 to 3:00 and 2:30 to 3:30 are different values that still clash. PostgreSQL can enforce this directly with an exclusion constraint, and its [documentation on range types](https://www.postgresql.org/docs/current/rangetypes.html) uses a meeting room reservation as the example. If your team is on Postgres and wrote overlap checks by hand, ask why.

### Limited quantity: change it in one step

For stock, tickets, or credits, do not read the number, subtract one in code, and write it back. Ask the database to reduce the count by one only if it is above zero, in a single statement. If it reports that nothing changed, you are sold out.

### Several things must be true together: lock the row

Sometimes the rule needs a look at several records before deciding. Then the code can lock the relevant row, so a second request waits its turn. PostgreSQL's [locking documentation](https://www.postgresql.org/docs/current/explicit-locking.html) covers this, along with the risk: two requests that each wait for the other will deadlock, and the database will cancel one of them. Keep the locked section short, and never call a payment provider while holding a lock. A slow card payment would then block everyone else who wants that item.

## The part that is a business decision

Payment takes time. Between "I want the last one" and "the card went through" there may be a minute or more. Who owns the item during that minute? That is your call, and there are three honest answers.

- **Hold it, with a timer.** The item is reserved for, say, ten minutes, and released if payment does not arrive. Good for events, travel, and appointments. You need a job that releases expired holds, and you need to notice when that job stops running.
- **First to pay wins.** Nobody holds anything. Simple, and it means someone will occasionally pay for something that has gone, so the refund has to be automatic. Acceptable for low-value items where that is rare.
- **Oversell on purpose.** Accept more than you have because some people cancel, or because you can restock. This is a legitimate policy if you chose it, wrote it down, and know what you offer the person who misses out.

The trouble starts when nobody chose, and the code picked the third option by accident.

## How to test it

Clicking through the flow proves nothing. Ask for an automated test that sends, for example, fifty purchase requests at the same moment for one remaining item, and confirms that exactly one succeeds and forty-nine get a polite refusal. It should run against the same type of database you use in production, since behavior differs between them.

Then check the past. Ask for a query that lists every slot with more than one booking, every item sold beyond its stock, and every code used past its limit. If the list is empty, you have lost nothing. If it has thirty rows, you have learned that support has been quietly handling this for months.

Do this before a launch, a sale, or a press mention. It belongs on the same list as [a load test before launch](/post-load-test-before-launch), and it catches something different: a load test asks whether the system stays up, while this asks whether it stays correct.

## When it already happened

Contact both customers the same day. Decide the rule in advance, and earliest confirmed payment is the easiest to defend. Offer the other person a real alternative and a refund without making them ask. Then have your engineer write down the two timestamps. If they are within a second or two, you have this bug. If they are hours apart, you have a different one, possibly [customers seeing old data after a save](/post-customers-see-old-data-after-saving).

One such bug in checkout often means others nearby, because the same person wrote them with the same assumption. A [technical teardown](/teardown) looks for that kind of pattern across the codebase. If you have a launch date and are not sure what will hold, [book a call](/book-a-call) before it rather than after.

## FAQ

### Is this a sign that my engineer is not good?

Not by itself. It is easy to miss, it passes ordinary testing, and AI-written code can contain it just as easily. A better signal is the response: an engineer who says "the database should enforce that" understands it, and one who says "I cannot reproduce it" needs help.

### Does it matter if we are still small?

Traffic matters less than timing. Fifty customers who all receive the same "booking is open" email can trigger it. If your product never has two people wanting one thing, it can wait.

### Will the fix slow down checkout?

A unique rule or a single conditional update adds very little work. Locks can slow things down if they are held too long, which is why payment should happen outside them.
