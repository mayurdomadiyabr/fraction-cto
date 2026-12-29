---
title: 'One customer, two accounts, and a ticket saying the data is gone'
slug: same-customer-two-accounts
date: '2026-12-29T02:43:22.722Z'
category: Pattern recognition
excerpt: >-
  A Google login on top of an old password account can create an empty twin. How
  to link logins safely and merge the duplicates you already have.
description: >-
  Why one customer ends up with two accounts, why auto-linking by email is
  risky, and how to merge duplicate users without losing data.
author: The founder of Fraction
readTime: 6
draft: false
---

If a customer says their data has disappeared, check whether they have two accounts before you look for lost data. It often happens when someone signs up with an email and password, comes back later, clicks "Continue with Google", and lands in a fresh, empty account. Nothing was deleted. Your app decided that the same human was two people. The remedy is to link the logins safely, merge the accounts you already have with care, and change signup so it stops happening.

The careful part is real. Joining accounts because two emails match is a well-known way to let one person into another person's account.

## How one person becomes two

- **Two ways to log in.** An email signup in January and a Google login in March. Many login systems treat these as unrelated unless told otherwise. Auth0, for example, says in its [account linking documentation](https://auth0.com/docs/manage-users/user-accounts/user-account-linking) that it treats all identities as separate by default.
- **Capital letters and stray spaces.** `Sam@acme.com` and `sam@acme.com` saved as two different users, because the address was stored exactly as typed.
- **Hidden email addresses.** Sign in with Apple lets a user hide their real address and gives you a relay address. It will not match the one they used before.
- **Work and personal.** Someone tried the product with a personal address, and then their company bought it and invited the work address.
- **An invite that ignored the existing account.** A colleague invites `sam@acme.com`, and the invite flow creates a new user without checking.

## What it costs you

The support ticket is the visible part. The rest is quieter:

- Two subscriptions for one person, and a refund request when they notice.
- A trial that can be restarted forever by switching login method.
- User counts that are too high and retention that looks worse than it is, because the first account appears to have left. This is one route to [three dashboards with three customer counts](/post-three-dashboards-three-numbers).
- Privacy requests that are only half done. If someone asks you to delete their data and you delete one of two accounts, you have not done what they asked.

## Find out how many you have

Ask for three counts:

1. Users whose email is the same once you lowercase it and trim spaces.
2. Users who share a billing customer, a phone number, or a full name inside the same company account.
3. Support tickets in the past three months containing phrases like "my data is gone", "empty account", or "can't see my projects".

The first is exact. The second will include false matches, so treat it as a list to look at rather than a list to merge. The third tells you how much it hurts. If all three are near zero, fix signup and move on.

## Stop new ones first

Do this before any merging, or you will be cleaning up while the tap is running.

**Store emails in one form.** Lowercase and trim before saving, and add a rule in the database so that two users cannot share an address. Existing duplicates have to be resolved before that rule can be switched on, so have your engineer apply the cleaning to new signups now and add the rule afterwards.

Do not go further and strip dots or plus signs from addresses. That is how Gmail works, not how email works in general, and at another provider those can be different people.

**Recognize the person at the door.** When somebody uses "Continue with Google" and that email already has a password account, do not create a second account silently, and do not join them silently either. Show a message: "You already have an account with this email. Log in with your password once to connect Google." It is one extra step, one time.

**Check on invite too.** If the invited address exists, attach the existing user to the new team.

## Why automatic linking is dangerous

Suppose your app lets people sign up with an email and password without confirming the address. An attacker registers with your future customer's email and waits. Months later the real person arrives and clicks "Continue with Google". Your app sees a matching email and helpfully joins the two. The attacker's password still works, and now it opens the real customer's account.

The reverse also exists: a login provider that passes along an email address it never verified. An attacker claims an address there, and your app trusts it.

So the rule is simple to state. Link only when the person has just proved control of both logins. Auth0's documentation gives the same advice: request authentication for both accounts before linking. If you want one safe shortcut to discuss with your engineer, it is linking when both sides have a verified email, from providers you have deliberately decided to trust. An unverified address on either side should always mean asking.

If you are using a login provider, much of this is a setting or a documented flow rather than code you write. That is one of the better arguments for [buying your login instead of building it](/post-build-your-own-auth).

## Merging the accounts you already have

Merging is hard to undo, so treat it as a small project, not a query somebody runs on a Friday.

**Pick the survivor by rule.** The account with the active subscription wins. If neither or both have one, choose the older account with real activity. Write it down so that support and engineering give the same answer.

**List everything a user can own.** Projects, files, comments, team roles, API keys, billing records, notification settings, consent choices. The usual failure is moving the obvious items and leaving behind something nobody thought of. Login tools may not cover this either: Auth0 notes that metadata from the secondary account is discarded when accounts are linked, unless you merge it yourself.

**Decide what happens on conflict.** If the two accounts have different roles in the same team, never quietly take the higher one. If one opted out of marketing, the opt-out wins.

**Never merge across companies without asking.** A person's work account belongs, in practice, to their employer. Joining it with a personal account can hand company data to someone after they leave. Leave these separate and let the person switch between them.

**Mark, do not delete.** Keep the losing account as "merged into" the other, with a record of what moved, for at least a few weeks. If a customer says something is missing, you can answer.

Do the first ten by hand, with the customer's agreement. You will discover the item you forgot to list. Only then decide whether the volume justifies a tool. For many early products, a written support procedure is enough.

## What to do this week

1. Get the three counts.
2. Lowercase and trim emails on every signup and invite.
3. Find out what your app does today when a Google login matches an existing password account. Try it yourself with a spare address. It takes five minutes, and it is the most useful test here.
4. Check whether email addresses are verified before an account can be used.

If step 3 joins the accounts without asking you to prove anything, treat it as a security fix and move it to the front of the queue. If you want somebody outside the team to check the login flow, a [technical teardown](/teardown) covers it, and you can [book a call](/book-a-call) if you have already found something worrying.

## FAQ

### Can support simply change the email on one account?

Sometimes, and it is the wrong habit. It leaves the data in two places, and an email change made on request is a classic way to steal an account. If you do it, verify the person through both addresses first.

### Should we remove social login to avoid all this?

No. It removes one cause and annoys people who rely on it. Handling the match properly at login solves the same problem.

### Do both accounts need to be deleted when someone asks for erasure?

If both hold that person's data, assume yes, and get legal advice for your situation. This is why the search should cover every account that belongs to a person, not only the one they wrote from.
