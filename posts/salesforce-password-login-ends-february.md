---
title: Salesforce ends password logins for apps on Feb 20. Check yours
slug: salesforce-password-login-ends-february
date: '2027-01-01T03:30:21.384Z'
category: Vendors
excerpt: >-
  Old integrations that log in with a stored Salesforce password stop working on
  February 20. How to find them and what to replace them with.
description: >-
  Salesforce retires the OAuth username-password flow on Feb 20, 2027. Find
  affected integrations, pick a replacement, plan it.
author: The founder of Fraction
readTime: 7
draft: false
---

On February 20, 2027, Salesforce stops accepting one old way for software to log in: the OAuth "username-password flow", where a stored username and password are swapped for an access token. Any integration still using it will fail the next time it asks for a token. To find out whether you are affected, filter Login History in Salesforce for that login type today. If you cannot finish in time, an admin may be able to request one 90-day extension, and that option opened on December 22.

This affects two kinds of startup. One uses Salesforce as its own CRM, with a few scripts attached. The other sells a product that connects to its customers' Salesforce. The second group has far more to do, because each customer's setup may need a change that only the customer's admin can make.

Dates and rules below come from Salesforce's article [on retiring the username-password flow](https://help.salesforce.com/s/articleView?id=005461279&type=1). Give that link to whoever does the work, and have them read the live version, since the date has already moved once.

## What is ending, without the jargon

When two systems talk, the caller has to prove who it is. The old method is the simplest one: keep a real user's Salesforce username and password in a config file and send them along. It was quick to build, so it ended up in nightly syncs, lead forms, reporting scripts and agency-built connectors.

Salesforce is ending it for a good reason. The password of a real person travels inside the request, and often sits in plain text somewhere.

What you will notice is an unhelpful failure. The request for a token is refused with the error `invalid_grant` and the description `authentication failure`. That reads like a mistyped password. Someone may spend a day resetting passwords that were never wrong.

A second retirement lands on the same day. The older [user-agent flow](https://help.salesforce.com/s/articleView?id=005461282&type=1), used by some browser and mobile apps, ends under a separate notice. Check for both while you are there.

## Are you affected? A twenty-minute check

Ask a Salesforce admin to do this in every Salesforce account you own:

1. Open **Setup**, then **Login History**.
2. Add the **Login Subtype** column to the view.
3. Filter for the OAuth username-password subtype.
4. List each application, the user it signs in as, and the last login time.

Then look at **Release Updates** in Setup. If the username-password retirement is not listed there, the flow is probably already blocked in your account. Accounts created in Summer '26 or later never had it.

If your product connects to Salesforce, have an engineer search the code as well, including scripts and workers:

- `grant_type=password`
- Settings named like `SF_PASSWORD` or `SF_SECURITY_TOKEN`

The second one is a hint and not proof. Old code can also log in through a different Salesforce interface, the SOAP login call, which has its own rules and its own timetable. If you find that, note it as a separate job.

Login History covers a limited period, so a job that runs once a year may not show up. Ask the finance person what runs at year end.

## The three cases, and what each one needs

### Case one: a script or internal tool you own

This is usually the easy one. Salesforce recommends the **client credentials flow** for system-to-system work with no person present. In plain terms, the app gets its own identity and secret, and an admin chooses which Salesforce user it acts as.

Three details cause most of the delays:

- **Pick a dedicated user for it.** Give that user only the access the job needs. Do not use the founder's admin account, which is how it was probably done the first time.
- **Use your own Salesforce domain.** This flow does not accept requests sent to the generic login address, so a script with that address built in needs editing.
- **Protect the secret.** Anyone who has the app's key and secret can get a token. Keep it where you keep other production secrets. If that place is a shared document, read [when you need a secrets manager](/post-secrets-manager-yet).

### Case two: a tool you bought

Your enrichment tool, call center software or data pipeline may be the one using the old login. You cannot fix their code. You can send one email:

"Does your Salesforce connection use the OAuth username-password flow in our account? If so, on what date does your replacement ship, and what does our admin have to change?"

The last part matters. Even when the vendor has a fix ready, somebody on your side often has to enter new credentials. Genesys, for example, has published [a migration guide](https://help.genesys.cloud/articles/salesforce-oauth-client-credentials-flow-migration-guide/) that asks each customer for a new key, secret and domain. A vendor's "we support it now" does not mean your account has been switched.

### Case three: your product connects to customers' Salesforce

Treat this as a small project with a customer list, not a code change. If your setup screen asks customers for a Salesforce username, password and security token, you are almost certainly in scope.

Here the better replacement is normally the **web server flow**: the customer clicks "Connect Salesforce", signs in on Salesforce's own page, and approves access. Salesforce recommends adding a protection called PKCE. You stop holding customer passwords at all, which removes a bad answer from every future security review. You will hold tokens in their place, and [those need care too](/post-saas-integration-oauth-token-risk).

The code may take a week or two. The customers take longer. Somebody at each one must find the right admin, get approval, and click through the new connection. Start that clock first.

## A plan for the seven weeks left

Here is a hypothetical case: a twelve-person company with 40 customers connected to Salesforce using stored passwords.

- **This week:** count the affected customers. Name one owner. Confirm the date in Salesforce's article.
- **By January 15:** the new connection works in a test account. Turn the old flow off in that test account, so that anything you missed fails there first.
- **By January 22:** move two friendly customers. Write down every question they ask.
- **January 25 to February 12:** move everyone else, largest and slowest first. Send an email with the exact steps, and offer a fifteen-minute call.
- **February 12:** make a list of who is left, and phone them.
- **February 20:** somebody is watching. Alert on failed Salesforce logins per customer, not only on the total.

The phone calls are the part that founders skip. A customer who ignored three emails will still be angry on February 21, and will be right to say that the sync they pay for has stopped.

## Should you ask for the extension?

Salesforce lets an admin request [one 90-day extension](https://help.salesforce.com/s/articleView?id=005461279&type=1) through the release update in Setup, if the account offers it. It applies to one Salesforce account at a time. So if your product serves 40 customers, 40 different admins would each have to ask.

Use it for a specific reason: a vendor has given you a written date in March, or one large customer has a change freeze. Do not use it as the plan. Once enforcement has taken effect, turning the old flow back on is not a supported fix, so the request has to be made before then.

If you do take it, put the new date in the calendar with an owner. An extension with nobody's name on it is how the same emergency comes back in May.

## Use the work to clean up one more thing

While you have the list open, look at which user each integration signs in as. You will often find a person who has left, or an account with full admin rights doing a job that reads one table. Fixing that during the migration costs minutes. Fixing it later is a project nobody starts.

Then write down what you found: each integration, its owner, how it logs in, and when that login expires. Most companies discover they have [more connections than anyone knew about](/post-integration-sprawl). This is the second CRM login change due in February, after [HubSpot's on the 16th](/post-hubspot-oauth-v1-shutdown-february), so the list will be used again soon.

If nobody on your team can say how your systems log in to each other, that is a fair reason to get an outside view. Our [two-week teardown](/teardown) reviews your code, team and spend and ends in a prioritized fix list, and if you only need to talk through the February plan you can [book a call](/book-a-call).

## Frequently asked questions

### Will our integration stop at midnight on February 20?

Perhaps not at that minute. The block applies when an integration asks for a new token, so one that already holds a working token may continue until it needs another. Do not plan around that gap.

### Does this affect people logging in to Salesforce normally?

No. It concerns software that logs in through this particular OAuth flow. Your sales team's normal sign-in is a separate matter.

### We use Zapier or a similar tool. Are we safe?

Check and do not assume. If you connected by clicking through a Salesforce sign-in page, you are probably not using the old flow. Login History will show which login type the tool really uses.

### Can we reset the password to fix the error?

No. After enforcement the error still says `authentication failure`, even with the right password. Look at the status in Login History, which shows that the flow is disabled.

### What if our agency built the integration?

You still own the outcome. Send them the Salesforce article, ask which login flow they used, and ask for a date in writing. If they are no longer around, have someone search the code for the terms listed above.
