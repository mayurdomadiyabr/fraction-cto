---
title: 'MySQL 8.0 now costs extra on AWS, Google and Azure'
slug: mysql-8-0-extended-support-charge
date: '2027-01-02T02:45:11.298Z'
category: Decisions
excerpt: >-
  Google began charging on 1 January, Azure follows in February, and Amazon
  already does. What it costs and how to move to 8.4 safely.
description: >-
  MySQL 8.0 extended support fees: start dates for RDS, Cloud SQL and Azure,
  what you will pay, and a safe path to MySQL 8.4.
author: The founder of Fraction
readTime: 6
draft: false
---

If your product runs on MySQL 8.0 in the cloud, you are now paying extra for it, or will be within a month. Google Cloud SQL started charging for MySQL 8.0 extended support on 1 January 2027. Azure's published start date is 1 February 2027. Amazon RDS has been charging since 1 August 2026. The fix is to move to MySQL 8.4. Ask your engineer today which version you run, and get the upgrade on the calendar this month.

Nothing has broken, and nothing will break because of this. That is why it gets missed. The charge appears as one more line on a cloud bill that nobody reads closely.

## What happened

MySQL 8.0 came out in 2018, and a huge number of products were built on it. Its community support ended on 30 April 2026, which means the people who make MySQL no longer fix security problems in it. Cloud providers have agreed to keep patching it for a while, for a fee, and they call that extended support.

Here is each provider's own position, checked on 2 January 2027:

| Provider | Charging for 8.0 starts | Extended support ends |
|---|---|---|
| Amazon RDS for MySQL | 1 August 2026 | 31 July 2029 |
| Google Cloud SQL | 1 January 2027 | 1 July 2029 (version deprecated) |
| Azure Database for MySQL | 1 February 2027 | 31 May 2029 |

The sources are the [RDS version calendar](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MySQL.Concepts.VersionMgmt.html), Google's [extended support](https://cloud.google.com/sql/docs/mysql/extended-support) and [version](https://cloud.google.com/sql/docs/mysql/db-versions) pages, and Microsoft's [version policy](https://learn.microsoft.com/en-us/azure/mysql/concepts-version-policy).

One warning about Azure. Microsoft has moved this date more than once. Its [own blog post](https://techcommunity.microsoft.com/blog/adformysql/announcing-extended-support-for-azure-database-for-mysql/4442924) still says 1 January 2027, and points readers to the policy page for the latest timeline. The policy page says standard support ends on 31 January. Plan around the policy page, and check your January bill anyway.

## What it costs

All three charge by processor core, by the hour, on top of the normal price of the database.

- **Amazon:** AWS gives [worked examples](https://aws.amazon.com/blogs/database/upgrade-strategies-for-amazon-rds-for-mysql-8-0-to-8-4/) for its US East region. A 4-core database is about $292 a month in the first two years and $584 in the third. With a standby copy in a second zone it is about $576, because the standby is charged too.
- **Google:** the [pricing page](https://cloud.google.com/sql/pricing) lists $0.07 per core per hour in Iowa for the first two years and $0.14 in the third, with both doubled for high availability. By my arithmetic, a 4-core database running all month is about $204, or $409 with high availability. Committed use discounts do not apply.
- **Azure:** also per core per hour, with the third year at twice the rate. Get the number for your region from Azure's pricing calculator.

Now count your databases. Production is one. Then there is the standby, the read replica used for reports, staging, and the copy somebody made for a test last spring. Each running copy on 8.0 adds to the bill. A small company can easily be paying for four when it thinks it has one.

For scale, take a hypothetical startup on Amazon with a 4-core production database, a standby, and a single 4-core replica. AWS's own table puts that at $864 a month. That is over $10,000 a year to stay where you are.

## Are you affected?

Send your engineer or agency these three questions:

1. Do we run MySQL anywhere, and which version is each copy?
2. Is any of it on Cloud SQL, RDS, Aurora or Azure?
3. Is there an extended support line on last month's bill?

Three notes on the answers. If you are on **Aurora**, it has its own version numbers and its own dates, so look those up separately. If you run **MySQL on your own server**, nobody will bill you, and nobody is patching it either, which is worse. If you are on **PostgreSQL**, this does not apply, but version 14 has [a deadline of its own](/post-postgres-14-end-of-life-rds-bill) at the end of February.

## Moving to 8.4 without a bad night

MySQL 8.4 is the natural next step. It is a long-term release, and RDS lists standard support for it until July 2029. For most products the upgrade is a small project, not a rewrite. Three things deserve attention.

**Logins can fail.** This is the one that causes outages. MySQL 8.4 turns off an older password method, `mysql_native_password`, by default, and some applications and scripts still rely on it. AWS flags this among the key changes. Azure says it keeps the old method enabled but still recommends switching accounts to the newer one. Either way, have someone list every account that connects to the database, including the reporting tool and the nightly job everyone forgot.

**Some queries and settings change.** A few words are newly reserved, older replication commands are gone, and some performance defaults are different. Your test suite will catch part of this. Running the real product against an upgraded copy catches more.

**Going back is hard.** You cannot simply switch the version down again. On Amazon, a blue/green deployment keeps the old database running beside the new one, so you can switch back quickly. On Azure, the advice is to take a full backup first and restore it to a new server if you need the old version. Ask which of these your plan uses before anyone starts.

A sensible order looks like this:

1. Make a copy of production and upgrade the copy.
2. Point a test version of your product at it and use it for a few days, including reports, exports and scheduled jobs.
3. Fix what fails. Time how long the upgrade took.
4. Upgrade staging.
5. Upgrade production in a quiet hour, with a written way back and a named person who can call it off.

For a small product with decent tests, I would expect a few days of attention spread over two weeks. If you hear "two months," ask what is in the way. The answer is often an old framework or a library nobody has updated, and that is worth knowing for reasons that go well beyond this bill.

## When paying is the right choice

Extended support is not a scam. It buys security patches and time. I would pay it for a month or two if you are mid-launch, closing a round, or about to shut the product down anyway. Write the end date next to the decision.

I would not pay it because nobody got round to the upgrade. Once you have done 8.4, the same habit protects you next time: a short list of every major component, its version, and its end date, looked at once a quarter. The wider question of what to upgrade and what to leave is covered in [upgrade or defer](/post-dependency-upgrade-or-defer).

## What to do on Monday

- Ask the three questions above.
- Delete or switch off database copies nobody uses. That cuts the bill the same day.
- Put the upgrade on the calendar with an owner and a date.
- If you are on Azure, aim to finish before 1 February.

If the answers come back vague, or you are told the upgrade is risky and cannot say why, that is a good moment for a second opinion. A [technical teardown](/teardown) will show what is really in the way, or you can [book a call](/book-a-call) and bring the bill.

## FAQ

### Will my database stop working if I do nothing?

No. It keeps running, gets security patches from your provider, and costs more. At the end of the extended period, in 2029, Amazon and Google say they will upgrade it for you, on their schedule rather than yours.

### Can I turn extended support off?

On Google and Azure the way out is to upgrade. On Amazon you can change the enrollment setting, but AWS says a database already past its standard support date will then be upgraded automatically, possibly at once. Do not touch that setting before you have tested.

### Should we skip 8.4 and go to MySQL 9.7?

Amazon already lists 9.7, and its upgrade table goes from 8.0 to 8.4 and then from 8.4 to 9.7, so 8.4 is on the path anyway. Get there first, then decide.

### Is this a good time to switch to PostgreSQL?

Not because of this bill. Changing database type is a much larger project than moving up one version. If you have other reasons, plan it separately, and do not hold up the upgrade for it.
