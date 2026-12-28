---
title: HubSpot OAuth v1 ends February 16. Will your integration break?
slug: hubspot-oauth-v1-shutdown-february
date: '2026-12-28T01:42:44.911Z'
category: Vendors
excerpt: >-
  HubSpot retires its v1 OAuth endpoints on 16 February 2027. If your product
  has a Connect HubSpot button, here is what to find, change and test.
description: >-
  HubSpot OAuth v1 ends 16 Feb 2027. Find the callers, move to the 2026-03
  endpoints, and test token refresh before customer syncs stop.
author: The founder of Fraction
readTime: 7
draft: false
---

HubSpot's old OAuth endpoints stop being available on 16 February 2027. If your product connects to customers' HubSpot accounts and still gets its tokens from `/oauth/v1/token`, those connections will start failing after that date, because an app that cannot refresh a token cannot read or write anything. For most small codebases the change is modest: swap the endpoint, move token lookups to a new introspection call, and test a full install. The work is finding every caller, and doing it before mid-February.

The dates come from HubSpot's [v1 OAuth deprecation notice](https://developers.hubspot.com/changelog/v1-oauth-api-deprecation), announced on 12 May 2026. The step-by-step details are in its [migration guide](https://developers.hubspot.com/docs/api-reference/legacy/authentication/oauth-tokens/v1/migration-guide). Give both links to whoever does the work.

## Why this one is worse than a normal API change

When a vendor retires a data endpoint, one feature breaks. When it retires the token endpoint, every feature behind that login breaks.

OAuth is the system that lets a customer click "Connect HubSpot" in your product. HubSpot hands your app a short-lived access token and a longer-lived refresh token. Each time the access token expires, your app quietly asks for a new one. That request is what goes to the v1 endpoint, and it is what will be refused.

So the failure has an unhelpful shape. Your code may be otherwise perfect. Your contact sync may already use the newest API version. It stops anyway, for every connected customer, once their current access tokens run out. If your app treats a failed refresh as "the user disconnected", it may also mark healthy accounts as disconnected and email customers asking them to reconnect. Reconnecting would not help, since a new install also needs the token endpoint.

## Who needs to act

You are affected if code you own calls HubSpot's v1 OAuth endpoints. In practice that means:

- **Your product has a "Connect HubSpot" button.** This is the main case, and the urgent one.
- **An agency or contractor built a HubSpot app for you.** You own the outcome even if you have never seen the code.
- **You use an older library that handles HubSpot login.** The v1 path may be inside a dependency rather than in your own files.

You are probably not affected by this particular date if you only use HubSpot as a CRM through its own screens, or if you connect through an automation tool where the vendor owns the HubSpot app. In that second case it is still worth asking the vendor one question: "Are you off HubSpot OAuth v1 before 16 February?"

Private apps that use a fixed access token do not go through this login flow. They have a separate deadline later in the year, covered below.

## How to find every caller

HubSpot's guide lists three paths to search for:

- `/oauth/v1/token`
- `/oauth/v1/access-tokens`
- `/oauth/v1/refresh-tokens`

Search your main repository first, then the places people forget: background workers, serverless functions, webhook handlers, test suites, and one-off scripts. Search installed packages too, not only your own source.

Then check from the other direction. HubSpot says it notified Marketplace apps that recently called v1 endpoints, and that the email lists the app IDs. Find out who receives mail for your developer account. In a small company that is often a former contractor, or a shared inbox nobody opens. If your outbound requests are logged, search the last 30 days for `oauth/v1` as well, because a code search shows what could run and a log shows what does.

Write down each caller, its owner, and whether customers would notice if it stopped. If nobody can say who owns the integration, that is a finding of its own, and it is a common theme in [integration sprawl](/post-integration-sprawl).

## What actually changes in the code

The migration guide maps the old calls to a new version named 2026-03. In plain terms:

### Getting and refreshing tokens

Calls to `/oauth/v1/token` become calls to `/oauth/2026-03/token`. HubSpot says the response is identical to v1. Parameters must be sent as form-encoded body fields, not in the URL, so check any code that put them in a query string.

### Looking up a token

Some apps ask HubSpot which account a token belongs to, usually right after install. That was a GET request with the token in the address. It becomes a POST to `/oauth/2026-03/token/introspect`, with the token and your client credentials in the body. The response also changes: the token type value is different and there are new fields, including one that says whether the token is active. This is the part most likely to need more than a find and replace.

### Revoking a token

If your app cancels access when a customer disconnects, the old DELETE request becomes a POST to `/oauth/2026-03/token/revoke`. This is easy to miss, since nobody notices a disconnect that silently fails. It matters for security, though: a token you believe is dead may still work. See [the hidden risk in your integration tokens](/post-saas-integration-oauth-token-risk).

### Reading errors

HubSpot recommends basing your logic on the standard `error` and `error_description` fields. If your code matches on the text of an old message to decide whether a customer has disconnected, fix that now.

The reason for all this is sensible. The v1 endpoints accept tokens in the URL, and URLs end up in logs and browser history. While you are in the code, check whether your own logs have stored HubSpot tokens in request paths.

## A seven-week plan that leaves room for problems

There are about seven weeks between today and the deadline. You need very few of them, but aim to be finished well before the last one.

**Week 1: inventory.** Run the searches, read the notices, and name one owner. Decide whether anyone outside your team has to do the work.

**Weeks 2 and 3: change and test.** Use a HubSpot test account. Run the complete path: connect, wait for or force a token refresh, sync data, disconnect. The refresh is the step to insist on. A fresh install that works proves only half of the change.

**Week 4: release gradually.** Move a few accounts first if your setup allows it, and watch refresh failures for a couple of days before moving the rest.

**Weeks 5 to 7: margin.** Confirm from the logs that nothing calls v1. Leave the remaining time for the caller you did not know about.

Add one alert that counts failed token refreshes. A sudden rise across many customers means the problem is yours. One failure on its own is usually a customer who removed the app. That distinction will help you long after February.

If a contractor is doing this, ask for three things: the list of callers found, evidence of a successful refresh against the new endpoint, and the log search showing zero v1 calls. "We updated HubSpot" is not evidence.

## Do not stop at February

This is the first of several HubSpot dates in 2027. In a [September 2026 announcement](https://developers.hubspot.com/changelog/legacy-apis-and-legacy-apps-whats-going-unsupported-and-when), HubSpot said:

- Support for v4 APIs ends on 30 March 2027.
- Numbered API versions v1 to v3 become unsupported in September 2027.
- Legacy public and private apps must move to its newer project-based app model by September 2027.

Unsupported is not the same as switched off. HubSpot describes it as no more bug fixes, reliability improvements, or security updates. For apps in its Marketplace the consequences are sharper: an app still using v1 to v4 APIs after September 2027 loses its certification, and one on the old app model can be delisted.

HubSpot also advises moving straight from any old version to the date-based one, and not using v3 or v4 as a stop on the way. That affects your February work. If someone proposes moving your login code to the v3 OAuth endpoints because an older guide says so, point them at the current migration guide instead, or you may pay for the same job twice.

My suggestion is to keep the February change small. Fix the login, ship it, then plan the rest as a separate project with its own estimate. Bundling everything into one release puts a fixed date at the mercy of a much larger piece of work. And if HubSpot is central to your product, put the September work into your 2027 engineering plan now, while it is a line item and not an emergency.

If you want an outside check on what your product depends on and which dates are coming, that is part of a [technical teardown](/teardown). If you have an integration and nobody left who understands it, [book a call](/book-a-call), and bring the list of callers if you have it. Options for ongoing help are on the [pricing page](/pricing).

## FAQ

### When does HubSpot OAuth v1 stop working?

HubSpot says the v1 OAuth endpoints remain accessible until 16 February 2027. Plan to be off them before that day, not on it.

### Will my customers have to reconnect their HubSpot accounts?

HubSpot's guide describes changing endpoints in your code and does not list reconnecting customers as a step. Confirm it with your own test: take an account connected through v1, refresh its token through the new endpoint, and check that the sync continues.

### Is this the same as the Pipelines API V1 shutdown?

No. That was a separate change on 4 December 2026 affecting deal and ticket stages, covered in [our Pipelines API post](/post-hubspot-pipelines-api-v1-sunset). Fixing one does not fix the other.

### How long does the migration take?

For a small app with one HubSpot login flow, expect days rather than weeks, including testing. That is a rule of thumb. It takes longer if the login code is copied across several services, or if nobody on the team has worked on it before.
