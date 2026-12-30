---
title: 'One person, two companies, one email. Can your product cope?'
slug: one-user-two-companies-one-login
date: '2026-12-30T02:44:37.526Z'
category: Decisions
excerpt: >-
  Most early B2B products assume each user belongs to one company. When that
  breaks, what to change, and why early is far cheaper.
description: >-
  Why B2B products should let one login belong to several companies, how the
  data model changes, and what goes wrong in a late retrofit.
author: The founder of Fraction
readTime: 6
draft: false
---

If you sell to businesses, let one login belong to more than one company from the start. It costs one extra table while you have ten customers. Added later, it means revisiting nearly every permission check in the product. If you are already past that point, you can still do it safely, but treat it as a security project and not as a sign-up tweak.

The first sign is a support message: "It says my email is already in use." The person writing is an outside accountant who works with two of your customers.

## Who turns out to belong to two companies

Founders tend to picture a user as an employee, and employees do have one employer. The exceptions arrive sooner than expected:

- Accountants, bookkeepers and consultants who serve several of your customers.
- Agencies that manage the product on behalf of their clients.
- A founder who runs two businesses.
- A customer who wants a separate test workspace beside the real one.
- A group with three subsidiaries that must be kept apart.
- Your own support staff.

The first two groups deserve special attention. An accountant who likes your product will bring it to their other clients. If the second client's invitation fails because the email is taken, you have blocked a person who was about to sell for you.

## What people do when it does not work

They find ways around it, and each one costs you something.

**Plus addresses.** They sign up as `dana+acme@firm.example` and `dana+beta@firm.example`. Now one person has two passwords and two sets of notifications, and you count two users. This is the reverse of the problem in [one customer with two accounts](/post-same-customer-two-accounts), and it is harder to repair because it was done on purpose.

**Shared logins.** The client gives the accountant their own password. Your activity history now says the client did things the accountant did.

**Everything in one workspace.** The agency puts all of its clients in a single account. When one client leaves and asks for their data, nobody can separate it.

## The change in the data model

In the simple version, the users table has a `company_id` column. One user, one company, one role.

In the better version there are three things:

1. **User:** a person who can sign in. Email, password or single sign-on identity, name.
2. **Company:** the customer. Billing, plan, settings.
3. **Membership:** a row that connects one user to one company, with the role they hold there.

Dana now has one user record and two memberships: admin at Acme, read-only at Beta. The role sits on the membership, not on the person. That single detail is what the simple version cannot express.

If you are starting out, build this even if every user has exactly one membership for the first year. The interface does not have to mention it. Hide the company switcher when there is only one company to show.

Products that use a hosted login service may have part of this already, often under the name "organizations". Check before building your own. The comparison in [building your own authentication](/post-build-your-own-auth) applies here as well.

## Retrofitting it safely

The table is the easy part. The risk is that code all over the product asks "which company does this user belong to?" and expects one answer. After the change the right question is "which company is this user acting in at the moment, and are they allowed to?"

Get this wrong and Dana sees Acme's invoices while working in Beta. That is a data leak between two of your customers, which is the reason to go slowly.

A sensible order:

1. **Create memberships beside the old column.** Copy every existing user into one membership. Nothing visible changes.
2. **Put the current company in one place.** Every request should work out the company once, check the membership once, and hand the result to the rest of the code. If your code currently repeats this check on each page, fix that first. I wrote about why in [tenant isolation that depends on memory](/post-tenant-isolation-by-memory).
3. **Move permission checks from the user to the membership,** one area of the product at a time.
4. **Write the tests that matter.** A user with two memberships must not reach company B's records while acting in A, and must lose access to B the moment that membership is removed, without being signed out of A.
5. **Only then allow a second membership,** starting with one friendly customer.
6. **Remove the old column.** If it stays, somebody will use it again.

Ask for step four by name. A demonstration where switching companies works tells you nothing about whether the wrong data can be reached.

## Decisions that are yours, not the engineer's

These are product questions, and it is better to answer them before the work starts.

- **Where does the company appear?** Putting it in the web address, as in `app.example.com/acme/orders`, means a shared link opens in the right company, and two companies can be open in two tabs. Holding it as a hidden setting means changing company in one tab also changes the other, and someone will enter data in the wrong place.
- **What do notifications say?** Every email should name the company it concerns. "You have a new order" is useless to Dana.
- **Who pays?** Each company normally pays for its own members, so Dana counts as a seat in both. If accountants help you sell, consider making outside advisers free.
- **Who controls the login?** If Acme requires single sign-on or two-step verification, does that apply when Dana works in Beta? A common answer is to enforce each company's rule at the moment of entering that company.
- **What does "delete user" mean?** An admin at Acme can remove Dana from Acme. They must not be able to delete the login itself, because Beta depends on it. Two buttons that look alike need different words.

## When one company per user is fine

Consumer products do not need any of this. Nor do tools used only inside a single business. If customers require strict separation by contract, separate logins may even be what they prefer. Ask your next five customers one question: "Does anyone outside your company need access?" If two of them say yes, you have the answer.

If you have been quoted for this change and the number seems too big or suspiciously small, [book a call](/book-a-call). To find out how many places in your code assume a single company, a [technical teardown](/teardown) will count them.

## FAQ

### How do we merge people who already have two logins?

Offer it, do not do it automatically. Let the person prove that they control both addresses, move the memberships to one login, and retire the other. Matching on names alone will eventually join two different people.

### Is this the same as teams inside a company?

No. Teams divide people within one customer. Memberships connect a person to several customers. Some products need both, but build memberships first, because they are the boundary that protects one customer from another.

### Should our support staff get a membership in every customer?

Avoid it. Standing access to every account is a large risk if one staff login is stolen. Grant support access per case, for a limited time, and record it where the customer can see it.

### Does this affect our user numbers?

Yes. Users and memberships become two different counts. Decide which one you report, write the definition down, and use the same one with investors every time.
