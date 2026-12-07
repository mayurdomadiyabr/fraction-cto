---
title: Do you need MFA enforced on every account yet?
slug: do-you-need-mfa-enforced-yet
date: '2026-12-07T04:34:17.765Z'
category: Knowing when
excerpt: >-
  Why MFA is the one security control that should not wait, which accounts come
  first, and when to move admins to security keys.
description: >-
  Why startups should enforce MFA on every account from day one, which accounts
  matter most, and when to switch to security keys.
author: The founder of Fraction
readTime: 5
draft: false
---

Short answer: yes, you need MFA enforced on every company account now, from the first day you have customer data or company money anywhere. This is one of the few "do you need it yet" questions where the answer does not depend on stage. What does depend on stage is the kind of MFA. Start with app-based codes or passkeys everywhere, then move admins and anyone with production access to phishing-resistant security keys or passkeys as soon as you have customers who would be hurt by a breach.

Most of my posts in this series argue for waiting. This one does not, and the reason is cost. Turning on MFA takes an afternoon. Recovering from a taken-over admin account can cost weeks, a customer, or a round.

## Why this is not a "later" decision

The evidence on basic MFA has been clear for years. In a 2019 study with New York University and UC San Diego, Google reported that adding a phone-based second factor to an account blocked 100% of automated bot attacks, 96% of bulk phishing attacks and 76% of targeted attacks in their data. The same research found that no users relying only on security keys fell to targeted phishing during the study. You can read [Google's write-up of the research](https://security.googleblog.com/2019/05/new-research-how-effective-is-basic.html).

The pattern I see at startups matches that. The account takeovers that hurt are almost never clever. A founder reuses a password, a contractor's laptop has malware, someone types their Google password into a fake login page. MFA stops most of these outright.

There is also a sales reason. Enterprise security questionnaires almost always ask whether MFA is enforced for all employees and for administrative access. "Yes, enforced, with security keys for admins" is an answer that ends the line of questioning. "Most people have it on" invites twenty follow-up questions.

## Enforced, not enabled

The gap I find most often is between enabled and enforced. Many teams have MFA turned on for the founders, while two contractors and an ex-employee's account still log in with a password alone. Attackers do not pick the strongest account.

Enforced means the system refuses to let anyone sign in without a second factor. In Google Workspace and Microsoft 365 that is an admin setting, not a request in the team chat. Check it in the admin console, not by asking around.

## Which accounts matter most

Not all accounts are equal. In order:

1. **Your identity provider**, whether that is Google Workspace, Microsoft 365 or Okta. Whoever controls it can reset every other password.
2. **Cloud provider root and admin accounts** for AWS, Google Cloud or Azure.
3. **Your code host**, such as GitHub or GitLab. Most code hosts let you require two-factor authentication for every member of an organization.
4. **Domain registrar and DNS.** Losing your domain means losing email, which means losing password resets.
5. **Payments and banking**, including Stripe and your bank portal.
6. **Production databases and admin panels.**
7. Everything else.

If you have shared logins on any of these, fix that first, because MFA on a shared account usually means a code that one person receives and everyone else asks for in chat. I covered how to unwind that in [the cost of shared admin logins](/post-shared-admin-logins). Also check where these accounts actually live; [a product running on a founder's personal accounts](/post-founder-personal-accounts-company-assets) has a different, bigger problem.

## Which kind of MFA, and when

### Day one: app codes or passkeys, everywhere

An authenticator app or a passkey is a big step up from passwords alone, and it is free. SMS codes are better than nothing, but they are weaker, because phone numbers can be moved to an attacker's SIM. Use them only where a service offers nothing else.

### First customers: phishing-resistant for admins

App codes and push approvals can still be phished: a fake login page asks for the code and relays it in real time, or an attacker sends push requests until someone taps "approve". CISA's guidance calls FIDO/WebAuthn, which covers hardware security keys and passkeys, the only widely available phishing-resistant MFA, and recommends it as the strongest option. See [CISA's fact sheet on phishing-resistant MFA](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf).

Once you hold customer data, move your identity-provider admins, cloud admins and anyone with production access to security keys or passkeys. Buy two keys per person, one as a backup, and register both.

### Growing team: SSO in front of everything

Past roughly ten to fifteen people, managing MFA app by app breaks down. Put your tools behind single sign-on through your identity provider, enforce strong MFA there, and you get one place to grant and remove access. It also makes offboarding a single action instead of a checklist of twenty tools. The [company-wide app access post](/post-apps-with-company-wide-access) covers the related problem of third-party apps that quietly got access to everything.

## What to do about recovery

MFA rollouts fail on recovery. Someone loses a phone, gets locked out, and an admin turns off MFA "just for now". Months later it is still off.

Decide the recovery process before you enforce:

- At least two admins on the identity provider, each with their own security keys.
- Backup codes stored in a company password manager, not in someone's notes app.
- A rule that resetting someone's MFA requires a video call or another check, because attackers do call help desks pretending to be locked-out employees.

## Signs you are behind

- Anyone can sign in to your email, cloud or code host with only a password.
- You share a login for any admin account.
- Your cloud root account has no MFA, or its MFA device belongs to someone who left.
- A security questionnaire asked about MFA and the honest answer was "mostly".
- Contractors use personal accounts with no MFA requirement to reach company systems.

If any of these are true, fix them this week. None of them need a budget.

## FAQ

### Is SMS two-factor good enough?

It is much better than a password alone, but it is the weakest common form of MFA because phone numbers can be hijacked. Use an authenticator app or passkeys where available, and security keys for admins.

### Do contractors need MFA too?

Yes. Contractors often have broad access and weaker device security. Require the same MFA policy for anyone with access to company systems.

### Do we need MFA before SOC 2?

You need it regardless of SOC 2. Auditors and enterprise buyers will expect it, but the real reason is that it prevents the most common account takeovers.

### Should our product offer MFA to customers?

That is a separate decision. Enterprise buyers often ask for SSO and MFA support in your product; see [enterprise SSO: build or buy](/post-enterprise-sso-build-or-buy). This post is about your own team's accounts.

### What does it cost?

Authenticator apps and passkeys are free. Hardware keys cost a modest amount per key, and you want two per person with admin access. The main cost is an afternoon of setup.

If you want someone to check how exposed your team's accounts are, that is part of a [technical teardown](/teardown), or you can [book a call](/book-a-call).
