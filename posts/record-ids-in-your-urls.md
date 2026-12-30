---
title: Your URLs may be telling customers how many customers you have
slug: record-ids-in-your-urls
date: '2026-12-30T02:44:38.060Z'
category: Decisions
excerpt: >-
  What numbered IDs in your web addresses reveal, the security hole they can
  expose, and when switching to random IDs is worth it.
description: >-
  Numbered IDs in URLs reveal your volume and make access bugs easy to exploit.
  What to check first, and when to change to random IDs.
author: The founder of Fraction
readTime: 6
draft: false
---

If the address of an invoice in your product ends in `/invoices/1042`, anyone who receives it can estimate how many invoices you have ever issued. That is a small embarrassment. The larger question is what happens when they change it to 1041. If they see somebody else's invoice, you have a data leak, and hiding the number will not fix it. Check that first. Then use random IDs for anything new that customers can see, and change old ones only where the number itself is a problem.

You can carry out the important check yourself in ten minutes, without an engineer.

## The ten-minute check

Create two test accounts in your product, as two separate companies. Do not use a real customer's account.

1. In account A, create a record of each main type: an order, an invoice, a file, a project.
2. Copy the web address of each one.
3. Sign in to account B in a different browser.
4. Paste each address.

Every one of them should say "not found" or refuse access. If account B can see a record that belongs to A, stop reading and tell your engineer today. It means the product checks that somebody is signed in, but not that this record is theirs.

Then test the less obvious routes: links to download a file or PDF, links inside emails, and the print view. These are often built later by somebody in a hurry. Your engineer should run the same test against the API directly, since a screen can hide a record that the API behind it still returns.

## Random IDs do not fix a missing check

It is tempting to replace 1042 with a long random string and call the hole closed, because nobody can guess the next one. OWASP, the reference most security reviewers use, is clear on this in its [guidance](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html): even with complex identifiers, access control checks are essential. It treats random identifiers as an extra layer of defence.

The reason is practical. Long IDs leak in ordinary ways. They appear in browser history, in forwarded emails, in screenshots sent to support, in log files, and in exports. A former employee has them in old messages. If knowing the ID is all it takes to open the record, every one of those places is a key.

So the order matters: fix the permission check, add a test that proves it, and only then think about how the IDs look. If those checks rely on each developer remembering to add them, read [tenant isolation by memory](/post-tenant-isolation-by-memory) next.

## What the numbers give away

With the access check in place, numbered IDs are a business matter and not a security emergency. They still say more than most founders realise.

**Your size.** A prospect whose new account is number 87 knows they are not joining thousands of others, whatever the home page says.

**Your growth.** Consider a hypothetical competitor who creates one free account on the first of each month. The first is number 2,310, the next 2,365, the next 2,398. They now have your monthly sign-ups, and can see that they are slowing down, for the price of a few minutes a month.

**Your order volume.** The same trick works with order numbers, for anyone willing to buy something twice.

Whether you should care depends on who is looking. A business with 87 customers and a strong product should probably just say so. A company in the middle of a fundraise may prefer that its numbers come from its own deck.

## What to use instead

The usual answer is a UUID, a long identifier which looks like `3f0c9a52-...`. Two kinds are worth knowing by name, because your engineer will bring them up.

- **Version 4** is random. It says nothing about when it was made or how many came before.
- **Version 7** starts with a timestamp, so new ones sort in order of creation. That is kinder to database indexes. PostgreSQL 18 can [generate both](https://www.postgresql.org/docs/18/functions-uuid.html). The trade is that anyone holding a version 7 ID can work out when the record was created.

For most records a creation time is harmless. For a few it is not, such as an account whose sign-up date you would rather keep private.

Neither kind should serve as a password. A link that opens something without signing in, such as a shared document or a password reset, needs a separate secret token made for that purpose, with an expiry date and a way to cancel it.

## You do not have to replace the numbers

Changing the main ID of every table in a working product is a big, risky job. Every connection between tables uses it, and so does everything outside that has stored it: integrations, spreadsheets, bookmarks.

The cheaper approach is to keep the number inside and add a second, public ID:

1. Add a `public_id` column to the few tables that customers can see. Fill it in for the existing rows.
2. Use the public ID in web addresses, emails, exports and the API.
3. Keep the number for links between tables, where nobody outside sees it.
4. Redirect old addresses to the new ones for a while, with the same permission check, so that bookmarks keep working.

If you have a public API, the old IDs are part of a promise to the people who built on it. Return both for a period, and announce a date before you remove the old one.

For a new product, or a new table in an old one, use the better ID from the start. It costs nothing at that point.

## People still need short numbers

Do not take away the invoice number. Customers read it out over the phone, and accountants expect a sequence. In many countries, tax rules require invoice numbers to run in order, so ask your accountant before changing them.

The fix is to separate two jobs. The ID in the address identifies the record for the computer. The number on the page is a label for people, and it can count separately for each customer, so that everyone's first order is number 1. That gives nothing away about your total, and it is easier to read. Starting your own count at 1000 is an old trick that hides the size of a very young company, but not its growth.

## What I would do this week

- Run the two-account check, including downloads and email links.
- Ask for one automated test per record type that proves company B cannot open company A's record.
- Choose a default for new tables and write it down as a [short decision record](/post-architecture-decision-records-yet).
- Leave the old tables alone unless the numbers really bother you.

If the check failed and you want to know how far the problem reaches, a [technical teardown](/teardown) looks at exactly this. For a quick opinion on what your engineer has proposed, [book a call](/book-a-call).

## FAQ

### Will a security reviewer mark us down for numbered IDs?

A good one will test whether changing the number exposes another customer's data. If it does not, numbered IDs are likely to be a minor remark at most. If it does, expect it near the top of the report.

### Do random IDs slow the database down?

At early-stage sizes you are unlikely to notice. On very large tables, fully random IDs spread new rows across the whole index, which is the reason time-ordered versions exist. Your engineer can use version 7 inside the database and still show something else outside.

### Is a shorter random code acceptable?

Yes, if it is long enough that guessing is impractical and the database enforces uniqueness. Short codes suit things that people type by hand. Limit how many wrong guesses one visitor may make.

### We found that the check was missing. Do we have to tell customers?

Possibly. It depends on whether anyone actually reached data that was not theirs, and on the laws that apply to you. Keep the logs, fix the hole, and speak to a lawyer before deciding.
