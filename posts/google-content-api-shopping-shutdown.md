---
title: Google's Content API for Shopping is failing. Are you still on it?
slug: google-content-api-shopping-shutdown
date: '2026-12-29T02:43:47.758Z'
category: Vendors
excerpt: >-
  Google is rejecting a growing share of calls before a full shutdown in early
  2027. How to find your callers and what the Merchant API move takes.
description: >-
  Google's Content API for Shopping returns 410 errors ahead of an early 2027
  shutdown. How to check if you use it and move to the Merchant API.
author: The founder of Fraction
readTime: 7
draft: false
---

Google's Content API for Shopping was sunset on August 18, 2026, and it is now failing on purpose. Since September 1, requests from projects without an extension have been intermittently rejected with an HTTP 410 error, and Google says the failures will become more frequent until everything is switched off in "early 2027". The form to request more time stopped accepting submissions after December 11. If your own code sends products, prices, or stock to Google Merchant Center, move it to the Merchant API now.

If you sell through a platform that manages the feed for you, you probably have nothing to do. The rest of this post helps you work out which group you are in, and what the job involves.

## Are you affected?

Google's [sunset page](https://developers.google.com/shopping-content/guides/sunset) divides it into two groups.

**You are affected** if you have internal tools, scripts, or custom software that call the Content API directly. In practice that means things like:

- A nightly script that uploads your product list.
- A stock or price sync somebody wrote for your store.
- A connection an agency built and handed over.
- A feature in your own product that manages Merchant Center for your customers. This is the serious one, because their listings depend on you.

**You are probably not affected** if an ecommerce platform or its app connects to Merchant Center for you. Google says the platform partner handles the migration. Its [migration guide](https://developers.google.com/merchant/api/guides/compatibility/overview) names the Google & YouTube app on Shopify as an example where the merchant does not need to do anything.

Many stores are in both groups without knowing it: the platform app handles the main feed, and an old custom script updates sale prices.

## How to find out in ten minutes

Ask whoever has access to do these checks:

1. **Search the code** for `shoppingcontent.googleapis.com` and for "content" client libraries from Google. Include old repositories and small automation scripts, not just the main app.
2. **Search the logs** for `content_api_sunset` or for 410 errors from Google. That is the reason code Google returns. The error also includes the ID of the Google Cloud project making the call, which tells you whose it is.
3. **Look in Google Cloud.** In each project you own, open the list of enabled APIs and check whether Content API for Shopping has had recent traffic.
4. **Ask your agency or freelancer in writing** whether anything they built uses it, and whether it runs in your Google Cloud project or theirs.

The fourth is easy to forget. If the project belongs to an agency, the errors are in their logs and you will not see them.

## Why you might not have noticed

The API is not simply off. For now, only a portion of requests fail, and a retry may succeed. Most sync scripts retry automatically, so the job finishes, reports success, and takes a little longer than it used to.

Consider a hypothetical store that updates 2,000 prices each night. Its script tries each request three times. In September nearly everything gets through on the second attempt. As the failure rate climbs, a few dozen products miss all three attempts, and the script logs a line that nobody reads. The store then has a sale, and some items show yesterday's price on Google while the website shows today's. Nobody connects it to an API notice from last summer.

Google says plainly that retries are not a long-term solution, because the share of failing requests grows until all of them fail. It is a specific case of [background jobs that fail without anyone finding out](/post-background-jobs-fail-silently). If your listings have looked slightly stale this autumn, check this first.

## What the move involves

The Merchant API is a replacement, not a new version of the same thing, so changing the address in the code is not enough. Four differences deserve attention when you ask for an estimate.

### You must register first

Your Google Cloud project has to be linked to your Merchant Center account through a one-time [developer registration](https://developers.google.com/merchant/api/guides/quickstart/registration). Until that is done, calls are blocked with a 401 error saying the project is not registered with the merchant account. Three details can hold this up:

- The person or service account making the registration call needs admin access in Merchant Center.
- Most accounts need a verified website.
- The developer contact must be a real Google account email, not a service account. Choose an address your company controls, because Google sends service notices there. A freelancer's personal email is a poor choice.

Do this step today even if the code will take weeks. It is quick, and it is where missing access shows up. A project can also only be registered with one Merchant Center account at a time, so if an agency runs many merchants from one project, ask how they have set it up.

### Prices are written differently

Amounts are now sent in micros, meaning millionths of the currency unit. A price of 15.99 becomes 15990000. Get this wrong and the price is wrong by a very large factor, so check a handful of real products by eye before the new version goes live.

### Batch calls are gone

The old API let code bundle many operations with a method called `customBatch`. The Merchant API does not support it, and Google points developers to sending requests concurrently instead. A script built around batches needs its sending logic rewritten. This tends to be the part that turns a small estimate into a larger one.

### Names and identifiers changed

The Merchant API is split into smaller parts for products, inventories, accounts, and so on, and identifies each resource by a `name`. If your database stores the old identifiers, someone needs to check how they map.

## A sensible order of work

There is no fixed final date to plan backwards from. Google says "early 2027" and adds that the timing may change. Treat that as a reason to move sooner.

1. **Today:** find the callers and confirm which Google Cloud projects they run in. Register the project.
2. **Next:** move the calls that change prices and stock. Those are the ones that mislead customers when they fail.
3. **Then:** the full product upload, followed by reporting and account settings.
4. **Before switching:** run the new code on a small group of products, and compare what appears in Merchant Center with your store.
5. **After switching:** turn the old script off completely, and disable the old API in that project once nothing uses it. Two scripts updating the same product will overwrite each other.

While that is under way, add one alert: if the share of failed requests passes a level you choose, a person gets a message. And know your fallback. Merchant Center can also take products from a file, which is less immediate but can keep listings alive if the API goes dark before your code is ready. Test it on a few products rather than assuming.

If you have an approved extension, check its end date. Google says extensions do not run past the final shutdown.

## Is it worth migrating at all?

Ask this before paying for the work. If the custom script exists because your platform's app was missing something three years ago, that gap may have closed. Turning off the script and using the standard app could be cheaper than rewriting it, and it makes the next shutdown somebody else's problem. Keep custom code only where it does something the app cannot, such as pricing rules or stock from a system the platform does not know about.

There will be a next one. Meta, for example, [removes an old version of its Graph API in January](/post-meta-graph-api-v21-removal-january). One page listing each outside API you call, who owns it, and where its notices are sent is enough to stop these being surprises.

If an agency built the integration and has gone quiet, or its quote seems high for the work described here, a [technical teardown](/teardown) will tell you what is really there. If you only need a second opinion on the estimate, [book a call](/book-a-call).

## FAQ

### What is the exact shutdown date?

Google has not given a day. Its page says "early 2027" and notes that the timing may be revised. The page is the place to check, and it was last updated in December 2026 when I read it.

### Can I still get an extension?

The request form stopped accepting new submissions after December 11, 2026. Plan on the basis that you cannot.

### Will my products disappear from Google when the API is switched off?

The shutdown stops your code from sending updates. What follows depends on how your products were added and how long they stay valid without a refresh, so do not count on them lasting. Expect prices and stock to go stale first.

### Does this affect Google Ads?

The API being removed is the one that manages Merchant Center data. If your Shopping ads draw on that product data, out-of-date listings can affect them, even though the ads account itself is not being changed.
