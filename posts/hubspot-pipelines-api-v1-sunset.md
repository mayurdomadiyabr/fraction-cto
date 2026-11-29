---
title: HubSpot Pipelines API V1 shuts off December 4. Find your callers
slug: hubspot-pipelines-api-v1-sunset
date: '2026-11-29T06:41:44.825Z'
category: Vendors
excerpt: >-
  HubSpot retires Pipelines API V1 on 4 December 2026. Who it hits, how to find
  every caller in an afternoon, and what to migrate first.
description: >-
  HubSpot Pipelines API V1 stops working 4 Dec 2026. Find V1 callers, triage
  customer-facing syncs first, and migrate to the 2026-09 version.
author: The founder of Fraction
readTime: 6
draft: false
---

HubSpot is retiring its Pipelines API V1 on 4 December 2026. After that date, calls to V1 endpoints stop working. If your product, your sales operations scripts, or an integration an agency built for you reads or writes deal pipelines through V1, it will fail in the first week of December. The fix is to move those calls to a current, date-versioned Pipelines API, and with only days left, the realistic plan is: find every caller today, migrate the ones that matter this week, and make sure failures are loud, not silent.

The source for the dates is HubSpot's own [Pipelines API V1 sunset notice](https://developers.hubspot.com/changelog/pipelines-api-v1-sunset), published on 14 August 2026. It asks developers to move to version 2026-03 or newer and recommends the 2026-09 version. Read the notice and the linked reference before you start, because the request and response shapes differ from V1.

## Who this hits

Pipelines are the stages a deal or ticket moves through: "Qualified", "Demo booked", "Contract sent", "Closed won". Anything that needs to know those stages may call the Pipelines API. In the early-stage companies I work with, that usually means one of four things.

### Your product syncs with customers' HubSpot accounts

If you sell a tool that pushes deals or tickets into a customer's HubSpot, or reads their stages to show in your app, your integration probably looks up pipelines. If it was written a few years ago, it may still use V1. When it breaks, it breaks for every customer at once, and they will notice before you do.

### Your own sales and revenue reporting

Many founders have a script, a spreadsheet connector, or a small internal service that pulls deal stages for a board deck or a revenue dashboard. These are often written once by someone who has since left, and nobody remembers which API version they call.

### Agency or freelancer builds

If an outside team built your HubSpot integration, you may not know what it calls. Ask them directly, and ask for the answer in writing with the file names. If you no longer work with them, someone on your side needs to read the code.

### No-code automations

Automation platforms usually manage the HubSpot connection for you, and the vendor handles API migrations. Custom HTTP steps that call HubSpot directly are the exception. Check those by hand. If you have a lot of these, it is worth reading [when to switch from Zapier to native integrations](/post-zapier-or-native-integrations).

## How to find the callers in an afternoon

You are looking for anything that requests HubSpot's pipelines endpoints with V1 in the path. Legacy V1 paths typically look like `crm-pipelines/v1/pipelines/...`, so start there.

1. **Search every repository.** Search for `crm-pipelines`, `pipelines/v1`, and for your HubSpot client library calls that touch pipelines. Include old repositories, scripts folders, and serverless functions, not only the main product.
2. **Check your HubSpot developer account.** For apps you own, HubSpot's app monitoring view shows recent API calls. Use it to see which apps are still calling pipelines, then match each one to a piece of code.
3. **Check your logs.** If you log outbound requests, search them for the V1 path for the last 30 days. This catches the scheduled job that only runs once a month.
4. **Ask your vendors.** For any tool you pay for that connects to HubSpot, send a one-line question: "Do you call the HubSpot Pipelines API V1, and are you migrated before 4 December?" Keep the answers.

Write the results in a short list: what calls it, who owns it, what breaks if it stops, and whether it is customer-facing. That list is your plan.

## What to migrate first

With days, not months, you cannot treat everything equally. Triage like this.

**First: anything customer-facing.** If customers rely on your HubSpot sync, migrate it before the deadline, test it against a real HubSpot test account, and tell your customer success team what to watch for. A broken customer integration in the first week of December is a support queue and a renewal conversation you do not need.

**Second: anything that writes data.** A job that moves deals between stages or creates tickets can leave records in the wrong state if it half-fails. Make sure it either migrates or stops cleanly.

**Third: internal reports.** A board dashboard that is wrong for a week is embarrassing, not fatal. If you run out of time, switch it off and pull the numbers by hand for one cycle.

**Last: anything nobody uses.** You will almost certainly find a script that has not mattered in a year. Delete it. Old integrations are also a security risk, a point I made in [the hidden risk in your SaaS integration tokens](/post-saas-integration-oauth-token-risk).

## Doing the migration

For most small integrations, moving pipeline calls to the current API is a day or two of work for an engineer who knows the code. That is a rule of thumb; it can be much longer if the code is tangled or untested. The work usually involves:

- Changing the endpoint paths and the version you request.
- Updating how you read the response, because field names and nesting may differ. Map pipeline and stage IDs carefully: your code may store stage IDs, and getting the mapping wrong quietly puts deals in the wrong column.
- Re-checking the scopes your app requests, in case the new endpoints need different permissions.
- Testing against a HubSpot test or sandbox account with real-looking pipelines, including a custom pipeline, before touching production.

### Make failures loud

The most dangerous outcome is not an error. It is a job that fails silently and keeps reporting success. Before 4 December, make sure any HubSpot call that fails raises an alert someone actually reads. If you do nothing else this week, do this.

### Watch the holiday gap

The deadline lands just before the December slowdown. If the person who owns the integration is away later in the month, any fix needs to be finished, deployed, and checked before they go. Zendesk's [third-party Incremental API cutoff](/post-zendesk-incremental-api-third-party-cutoff) has the same shape, and if your product integrates with both, plan them together.

## What this says about your integrations

This is not the last vendor deadline you will face this winter. In the last few weeks alone, I have written about [Meta's Graph API v21 removal](/post-meta-graph-api-v21-removal-january) and [LaunchDarkly retiring older API versions](/post-launchdarkly-api-versions-retire). Each one is small on its own. Together they are a steady tax on a small team.

Two habits make the next one cheap:

- **Keep an integrations register.** One page listing every third-party API you call, the version, the owner, and where the code lives. It turns a week of searching into ten minutes.
- **Pin and watch versions.** Request a specific API version, and have someone subscribe to each vendor's developer changelog. Deadlines like this one are announced months ahead; the companies that get caught out are the ones nobody was reading for.

If you have more integrations than people to own them, that is a sign of [integration sprawl](/post-integration-sprawl), and it is worth fixing before it becomes a diligence question.

If you want help finding what will break, or a second pair of eyes on the migration plan, [book a call](/book-a-call). A broader review of your integrations and their risks is part of a [technical teardown](/teardown), and you can see how ongoing help is structured on the [pricing page](/pricing).

## FAQ

### When does the HubSpot Pipelines API V1 stop working?

HubSpot says V1 will be sunset on 4 December 2026, and that V1 endpoints will stop responding after that date. The notice was published on 14 August 2026 on HubSpot's developer changelog.

### Which version should I migrate to?

HubSpot asks developers to move to version 2026-03 or newer and recommends the 2026-09 version, which it describes as the latest version of the Pipelines API. Check HubSpot's API reference for the exact endpoints and response shapes before you change code.

### Does this affect HubSpot workflows I built in the HubSpot app?

Workflows built inside HubSpot are not API integrations you own, so the notice is aimed at code that calls the API. Custom code actions or webhooks that call the Pipelines API directly are the exception and should be checked.

### What if I cannot migrate in time?

Prioritise customer-facing and data-writing integrations, add alerting so failures are visible, and switch off internal reports you cannot move yet. Tell affected customers before the date, not after. A short, honest note is far better than a silent failure they discover themselves.
