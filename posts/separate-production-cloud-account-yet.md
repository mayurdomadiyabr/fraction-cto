---
title: Prod and dev share one cloud account. Split it yet?
slug: separate-production-cloud-account-yet
date: '2026-11-30T02:37:08.904Z'
category: Knowing when
excerpt: >-
  One cloud account for everything works until it does not. When to move
  production into its own account, and how to do it safely.
description: >-
  When to split production into its own AWS account, what AWS recommends, a
  simple target structure, and how to make the move without an outage.
author: The founder of Fraction
readTime: 6
draft: false
---

Your production database, your staging servers, the side project an engineer spun up last spring and the AI experiments from last month all live in one cloud account. Everyone with access can touch all of it. Nothing has gone wrong yet, which is exactly why nobody has prioritised fixing it.

The short answer: split production into its own cloud account once you have paying customers whose data lives there, or more than two or three people with cloud access, whichever comes first. On AWS, the guidance is explicit that production and non-production workloads should live in separate accounts, and the tool for managing several accounts costs nothing. The work is a few days for a small setup, and it gets harder every month you wait.

This post uses AWS terms because most of the startups we see run there. Google Cloud projects and Azure subscriptions follow the same logic.

## Why one account becomes a problem

A single account is fine on day one. It becomes a problem gradually, through a handful of predictable failures.

### Blast radius

A cloud account is the strongest isolation boundary you get by default. Inside one account, an over-broad permission, a leaked key or a mistaken script can reach everything. An engineer running a cleanup script meant for staging can delete a production resource with the same name pattern. With separate accounts, that script simply cannot see production.

### Permissions you cannot reason about

When everything shares one account, permissions drift toward "admin for everyone", because scoping access per resource is tedious. We see this constantly, and it is the same pattern as [everyone logging in as admin](/post-shared-admin-logins). Separate accounts let you give engineers broad freedom in development and narrow, audited access to production.

### Costs you cannot attribute

Experiments, forgotten instances and test data pile up next to production. When the bill doubles, nobody can say quickly whether it was customers or a test cluster left running. Separate accounts make the bill readable without a tagging discipline that small teams rarely keep.

### Diligence and enterprise questions

Investors and enterprise buyers ask how production is isolated and who can access customer data. "Production is in a dedicated account, access is limited to three named people and logged" is a much easier answer than "we scope it with IAM policies, mostly".

## What AWS actually recommends

AWS's [best practices for a multi-account environment](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices.html) and the Well-Architected guidance on [separating workloads using accounts](https://docs.aws.amazon.com/wellarchitected/latest/framework/sec_securely_operate_multi_accounts.html) both say to keep production separate from development and test in different accounts. The whitepaper on organising your AWS environment goes further, with organisational units for production, non-production, security and shared infrastructure.

You do not need the full enterprise structure. You need the first split. AWS Organizations, which ties accounts together under one bill, has [no charge to use](https://aws.amazon.com/organizations/getting-started/best-practices/).

## Signs it is time

- Real customer data is in the account, and more than a couple of people can read it.
- You have had a near miss: something deleted or changed in the wrong environment.
- Engineers or contractors you do not fully trust yet need cloud access.
- An enterprise questionnaire or investor asks how production is isolated.
- The account still belongs to a founder's personal email or sits inside a reseller's organisation. Fix that first; see [your product runs on a founder's personal accounts](/post-founder-personal-accounts-company-assets) and [your AWS account sits inside someone else's organisation](/post-cloud-account-in-reseller-organization).

If none of those applies, you are probably pre-revenue with one or two engineers, and the split can wait. Put a date on it rather than leaving it open-ended.

## A simple target structure

For a startup with up to roughly 20 engineers, this is usually enough:

| Account | What lives there | Who has access |
|---|---|---|
| Management | Billing and the organisation itself, nothing else | Founders, the CTO |
| Production | Customer-facing workloads and data | Two to four people, with logged access |
| Non-production | Staging, development, experiments | All engineers |
| Security or logs (optional) | Audit logs copied from other accounts | The CTO or security owner |

Keep the management account empty of workloads. It controls the others, so it should be the hardest one to get into.

## How to make the split without an outage

Moving production is the risky part, so most teams move the other way: they leave production where it is and move everything else out.

1. **Create an organisation** from the existing account, which becomes the management account if it holds billing, or create a fresh management account and invite the current one in.
2. **Create a new non-production account** and rebuild staging there, ideally from infrastructure code. If staging cannot be rebuilt from code, you have learned something important. See [do you need staging yet](/post-staging-environment-yet) for what a useful staging setup looks like.
3. **Move experiments and side projects** into non-production, or delete them.
4. **Tighten access to the old account**, which is now effectively production. Remove engineers who do not need it and turn on single sign-on so access is per person, not shared keys.
5. **Move secrets** so that production credentials are not readable from non-production; the options are in [do you need a vault yet](/post-secrets-manager-yet).

If production itself sits in a messy, personal or shared account, a planned migration to a clean production account is sometimes worth it. That is a bigger job: plan it like any other migration, with a rollback.

As a rule of thumb, the basic split takes two to five days of a competent engineer's time for a small stack already defined in code, and two to four weeks when nothing is. That is a planning range from what we have seen, not a guarantee.

## Mistakes to avoid

- **Over-engineering.** A dozen accounts for a five-person team creates friction without reducing much risk. Start with two or three.
- **Copying production data into non-production.** The split does little if staging holds a full copy of customer data. Use synthetic or masked data.
- **Leaving long-lived keys everywhere.** Move people to single sign-on with short-lived credentials as part of the split.
- **Forgetting the root user.** Each account has one. Secure it with strong multi-factor authentication and do not use it day to day.

## FAQ

### Does a second account double our cloud bill?

No. You pay for what runs in each account, and the organisation consolidates billing. Some shared services may be duplicated, but the cost is usually small.

### Can we use separate VPCs or projects instead?

Separate networks help, but they do not isolate permissions the way separate accounts do. On Google Cloud, separate projects play the account role. On Azure, separate subscriptions do.

### Do we need AWS Control Tower?

Not at first. It automates a larger multi-account setup and is useful later. For two or three accounts, Organizations alone is enough.

### Who should own the management account?

The company, through a shared, controlled email address and the founders or CTO. Never an individual engineer's personal login.

## What to do this week

List who has access to the account that holds production, and what else runs in it. If the list surprises you, schedule the split. If you want someone to look at the setup and tell you what to move first, a [technical teardown](/teardown) covers cloud access and isolation, and you can [book a call](/book-a-call) to discuss it.
