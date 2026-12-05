---
title: 'CircleCI legacy API shutdown: find your callers before January 1'
slug: circleci-legacy-api-shutdown-2027
date: '2026-12-05T03:08:29.426Z'
category: Vendors
excerpt: >-
  CircleCI GraphQL Unstable ends Jan 1, 2027 and nine v1/v1.1 trigger endpoints
  return 410 on Feb 1. How to find and fix callers.
description: >-
  CircleCI ends GraphQL Unstable on Jan 1, 2027 and removes v1/v1.1 trigger and
  rerun endpoints Feb 1. Find hidden callers and migrate.
author: The founder of Fraction
readTime: 7
draft: false
---

CircleCI is switching off two pieces of its legacy API in the next eight weeks. The GraphQL Unstable endpoint stops responding on January 1, 2027. Nine v1 and v1.1 endpoints that trigger, retry and SSH-rerun builds start returning HTTP 410 Gone on February 1, 2027. If any script, internal tool, Slack bot or agency-built deploy button calls those endpoints, it will fail on those dates.

The fix is usually small: find the callers, swap them to the v2 or v3 API, and test. The risk is that nobody on your team knows those callers exist. That is the part this post is about.

Both notices are on CircleCI's own changelog: the [GraphQL Unstable deprecation](https://circleci.com/changelog/deprecation-of-graphql-unstable-api-january-1st-2027/) (published September 3, 2026) and the [v1 and v1.1 trigger and rerun deprecation](https://circleci.com/changelog/deprecation-of-v1-and-v1-1-trigger-and-rerun-apis-february-1-2027/) (published October 7, 2026). Check them directly before you plan around the dates; vendors do move them.

## What exactly is changing

### January 1, 2027: GraphQL Unstable goes away

The endpoint at `circleci.com/graphql-unstable` reaches end of life. CircleCI says it was never meant to be a stable production API. After January 1, requests to it fail. Customers on CircleCI Server (self-hosted) are not affected by this one. CircleCI points users to its V3 REST API, and says to upgrade the CircleCI CLI to V1 if you are still on V0. No brownout dates are listed, so there is no warning outage before the cut.

### February 1, 2027: v1 and v1.1 trigger and rerun endpoints return 410

Nine specific POST endpoints are removed: the v1 and v1.1 calls that trigger a build for a project or branch, retry a build, and rerun a build with SSH. The date was extended from November 1, 2026, which CircleCI had sent by email earlier. This one applies to both cloud and Server. Other v1 and v1.1 endpoints, and the v2 and v3 APIs, are not affected.

The replacements are pipeline-based. To trigger, use the v2 pipeline endpoints (or `POST /api/v3/runs` on cloud). To rerun, use the workflow rerun endpoints in v2 or v3, which let you choose which jobs to rerun and include an SSH option. Server customers must use v2, because v3 is cloud only. The addressing changes too: v1 used `username/repo`, v2 uses `provider/organization/project`, and v3 uses IDs. That means you cannot always do a find-and-replace on the URL; some callers need a lookup step.

Since the October 7 notice, the affected endpoints return `Deprecation` and `Sunset` response headers. Almost nobody reads response headers from a deploy script, so do not count on that as your warning.

## Why this hits startups harder than it should

For a large company this is a ticket in the platform team's backlog. For a 10-person startup it is often invisible, for three reasons I see constantly.

**The caller was written by someone who left.** The "deploy to staging" Slack command, the script that reruns flaky builds overnight, the release dashboard. Written by a contractor or an early engineer in 2021, running fine ever since, owned by nobody.

**It was built by an agency.** Agencies often wire CI to their own tooling. When the engagement ended, the integration stayed and the knowledge left. I covered that general pattern in [what to do when a platform closes its API](/post-platform-closing-free-api).

**It runs from a place nobody checks.** A cron job on an old server, a Zapier step, a GitHub Action in a repository nobody opens, a personal API token in someone's laptop script. The [AI API key in a third-party tool](/post-ai-api-key-in-third-party-tool) problem is the same shape: credentials and calls scattered across tools with no inventory.

The failure mode is not dramatic. On February 1 a deploy button silently stops working, someone deploys by hand, and a week later nobody remembers which steps the old script did. That is how a release process quietly loses its safety checks.

## How to find your callers in an afternoon

This is the order I would work in. It assumes one engineer and read access to your code and accounts.

1. **Search every repository.** Grep for `graphql-unstable`, `/api/v1/project`, `/api/v1.1/project`, and `circleci.com/api`. Include archived repos, infrastructure repos, and any internal tools repo. Also search for the CircleCI CLI and check its version.
2. **Search automation outside git.** Zapier, Make or n8n flows, Slack app configurations, cron entries on any long-lived server, and serverless functions. Look for CircleCI URLs and tokens.
3. **List the API tokens.** In CircleCI, review personal and project API tokens. Each token that exists is evidence of a caller somewhere. Ask its owner what uses it. Tokens owned by people who have left are your top suspects, and a security issue on their own.
4. **Check request logs if you have them.** If calls go through a proxy or you log outbound requests, filter for the affected paths. If you can call the endpoints yourself, the `Deprecation` and `Sunset` headers confirm which ones are flagged.
5. **Write the inventory down.** Caller, location, endpoint, owner, replacement. Five lines in a doc is enough. The goal is that the next deprecation takes an hour, not a week.

## Migrating without breaking releases

Once you have the list, the work is mostly mechanical, but a few points save pain.

- **Map, do not translate.** v1 triggered a build; v2 and v3 trigger a pipeline. If your config uses pipeline parameters, the new call may need them. Rerun is now workflow-based, so a "retry build 4512" script needs to find the workflow ID first.
- **Test against a non-production project.** Trigger and rerun calls have side effects. Point the new code at a test project before wiring it to production deploys.
- **Pick v2 or v3 deliberately.** Cloud customers are advised to start with v3, and v2 remains supported. If you run CircleCI Server, v2 is the only option for the trigger replacement. If you have both, standardise on v2 for now so you maintain one code path.
- **Replace personal tokens while you are there.** Moving a script to a new endpoint is the right moment to move it from a former engineer's personal token to a project-scoped token owned by the company.
- **Finish in December.** The GraphQL cut is on a public holiday, and the February cut lands on a Monday. Neither is a good time to discover a broken deploy path.

## A worked example

An illustrative composite. A seed-stage company with six engineers uses CircleCI for builds. An agency built the first version of the product and left 18 months ago. Nobody has looked at CI beyond the config file.

The search takes about three hours. It finds three callers. A Slack slash command, hosted on a small serverless function, triggers staging deploys through the v1.1 branch endpoint using a personal token belonging to the agency's lead developer. A nightly script on an old utility server retries failed builds through the v1 retry endpoint. An internal release dashboard reads build status through GraphQL Unstable.

The fixes take an engineer a day and a half: the Slack command moves to the v2 pipeline endpoint with a project token, the retry script is deleted because flaky tests should be fixed rather than retried at night, and the dashboard moves to v3 reads. The agency token is revoked. The team adds the three callers to a short integrations list in their runbook.

Without the search, the dashboard breaks on January 1, the Slack deploy breaks on February 1, and both get diagnosed under pressure.

## What this says about your setup

A deprecation like this is a cheap test of operational health. If you can list every system that calls a given vendor in under an hour, you are in good shape. If you cannot, the gap is the same one that shows up in technical diligence, vendor changes and the day a key engineer leaves. Our post on [vendor abstraction layers](/post-vendor-abstraction-layer) covers when it is worth wrapping vendor calls, and the [AI model deprecation risk](/post-ai-model-deprecation-risk) post applies the same thinking to model providers.

If you want someone to run that inventory across CI, cloud and third-party tools, a [technical teardown](/teardown) covers it, and you can [book a call](/book-a-call) to talk through your setup.

## FAQ

### Are all CircleCI v1 endpoints going away?

No. This notice covers nine specific trigger, retry and SSH rerun endpoints in v1 and v1.1. CircleCI states other v1 and v1.1 endpoints are not affected by it. Watch the changelog for further notices.

### We use CircleCI Server. Does this affect us?

The GraphQL Unstable shutdown does not affect Server customers. The v1 and v1.1 trigger and rerun removal does, and Server customers must migrate to the v2 endpoints because v3 is cloud only.

### Will there be a brownout before the cut?

Neither notice lists brownout dates. Plan as if the first failure you see is the real one.

### Is it worth replacing CircleCI instead?

Not because of this. Changing CI providers is a much bigger project than updating a handful of API calls. Decide on CI providers for cost and fit, not because one deprecation landed. See our [pricing](/pricing) if you want help making that call properly.
