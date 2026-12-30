---
title: Let's Encrypt cuts certificates to 64 days in February. Check now
slug: lets-encrypt-64-day-certificates
date: '2026-12-30T02:45:19.933Z'
category: Vendors
excerpt: >-
  On February 10, 2027 the default certificate drops from 90 to 64 days. Who is
  safe, whose renewal job breaks, and how to check.
description: >-
  Let's Encrypt moves to 64-day certificates on February 10, 2027. How to find
  renewal jobs that will break, and what to change first.
author: The founder of Fraction
readTime: 7
draft: false
---

From February 10, 2027, certificates issued by Let's Encrypt under its default settings will last 64 days instead of 90. If your hosting platform handles certificates for you, you most likely have nothing to do. If a server of yours renews on a fixed timetable, such as "every 80 days", the certificate will run out before the job does, and visitors will see a full-page security warning. Finding out which group you are in takes about half an hour.

Nothing breaks on February 10 itself. That is what makes this one easy to miss.

## What is changing

Let's Encrypt is a free, widely used provider of the certificates behind the padlock in the browser. In its [October 2026 announcement](https://letsencrypt.org/2026/10/07/64-day-certs) and an [earlier post](https://letsencrypt.org/2025/12/02/from-90-to-45) it set out these steps:

| Date | Certificate lifetime by default |
|---|---|
| Today | 90 days |
| February 10, 2027 | 64 days |
| February 16, 2028 | 45 days |

The change applies to certificates issued or renewed on or after each date. Let's Encrypt says that it will not revoke valid certificates as part of this. A certificate you receive on February 9 still lasts its full 90 days.

The rest of the industry is moving too. Under the [rules that certificate authorities follow](https://cabforum.org/working-groups/server/baseline-requirements/requirements/), no public certificate issued on or after March 15, 2027 may last more than 100 days, whoever sells it. The limit today is 200 days, and in March 2029 it falls to 47. If you buy certificates by hand from another company, the March date is the one for your calendar.

## Who can relax

- **Sites on a managed platform.** If your host or content delivery network issues the certificate and you have never thought about it, renewal is their job. Confirm it, but do not lose sleep.
- **Servers with a modern, standard setup.** Let's Encrypt says that people whose renewal software supports a feature called ARI should be all set. ARI lets the software ask Let's Encrypt when to renew, instead of assuming a number.
- **Renewal set to about two thirds of the lifetime.** This adapts by itself when the lifetime changes.

## Who should worry

The danger is a number that somebody typed in years ago. Let's Encrypt suggests searching scheduled jobs, scripts and written instructions for figures such as 60, 80 and 83.

- **A job that renews every 80 or 83 days** was cutting it fine with 90-day certificates. With 64 it fails every time.
- **A job that renews every 60 days** leaves four days of slack. If one attempt fails, over a holiday weekend for instance, you are offline. In 2028, with 45 days, it fails outright.
- **A person with a calendar reminder.** Somebody renews by hand every quarter. That stops working in the spring.
- **Renewal that works, but is never loaded.** The new certificate arrives on disk, and the web server keeps using the old one until it is restarted. With 90 days, an unrelated restart may have hidden this. With 64 there is less time for luck.

Hand-built servers are where these live: an old staging machine, a mail server, a VPN, the box an agency set up in 2023, a device in an office. The main website is often fine while the API behind the mobile app is not.

## Why it would break in June, not February

Take a hypothetical startup whose script renews every 80 days. It last ran on February 1, and received a 90-day certificate that is good until May 2. The script runs again on April 22 and receives a 64-day certificate, which expires on June 25. The next run is due on July 11. For 16 days in between, the site shows a warning to every visitor.

By then nobody connects the outage to a notice from the previous October. If you check your site in the middle of February and see a healthy padlock, you have learned nothing. You need to look at the renewal job, not at the site.

Shorter gaps fail sooner. Any fixed gap longer than 64 days will fail eventually.

## How to check in half an hour

1. **List every hostname that you run.** Website, app, API, admin, staging, mail, status page, and any customer domains. Certificate logs are public, so your engineer can look up every certificate issued for your domain, including forgotten ones.
2. **For each one, write down who issued the certificate and when it expires.** Your browser shows both when you open the site's connection details.
3. **For each one from Let's Encrypt, answer: what renews this?** A platform, a named program, or a person. "I think it is automatic" is not an answer.
4. **Where it is a program on your own server, ask three things.** Does it use ARI? If not, what triggers renewal? And does the web server reload afterwards?
5. **Ask your agency the same questions in writing** about anything they host for you.

This overlaps with the wider list in [when a domain or certificate expires](/post-domain-or-certificate-expired), which also covers domain names. If you have not done that one, do both together.

## What to change

**Update the renewal software first.** An old version may not support ARI. This is frequently the whole fix.

**Replace fixed gaps.** The better pattern is to run the check every day and let the software decide whether renewal is due. A daily run that usually does nothing is safer than a rare run that has to succeed.

**Test the entire path.** Force one renewal, and confirm that the live site serves the new certificate. Let's Encrypt's announced schedule had its separate test environment moving to 64 days in October, so your engineer can rehearse there without touching the real site.

**Add an outside alarm.** Let's Encrypt stopped sending expiry emails in June 2025, so if you were relying on those, nobody is warning you now. Use an uptime service that alerts when any certificate has fewer than 14 days left. With renewal at two thirds, a 64-day certificate should be replaced with around three weeks to go, so 14 days means that something has already failed and there is still time to fix it. Send the alert to more than one person. A renewal job is a typical example of [background work that fails silently](/post-background-jobs-fail-silently).

There is a second change on the same day, which matters to fewer teams. Let's Encrypt will remember that you proved control of a domain for 10 days, down from 30. It says that no action is needed unless your software was built to depend on that memory. If you manage certificates for many [customer domains](/post-customer-custom-domains-build-or-buy), ask your engineer to confirm that it was not.

## Is it worth moving off your own server for this?

Sometimes. If the only reason a person logs in to that machine is to keep certificates and updates alive, moving the site to a managed platform removes this job and several others. Do not start that move in the middle of an outage, though. Fix the timer now, which is quick, and consider the move separately.

If nobody can tell you what renews your certificates, that is worth knowing in itself. A [technical teardown](/teardown) will map it, along with the other things only one person knows. If you want help reading the answers your team or agency gives you, [book a call](/book-a-call).

## FAQ

### Do I need to replace my certificates before February 10?

No. Existing certificates stay valid until their printed expiry date. What needs attention is the process that will replace them.

### Will this cost more?

Let's Encrypt certificates remain free, and it says that its rate limits are not affected. The cost is the time to check, plus any clean-up that the check turns up.

### Why are they making certificates shorter?

A stolen or wrongly issued certificate is useful for less time, and short lifetimes push everybody towards automation. The whole industry has agreed to the direction, so changing provider will not avoid it.

### Can we go straight to 45 days and be done?

Yes, Let's Encrypt already offers a 45-day option that you can choose. It is a good way to prove your automation on a less important site. For most small teams, fixing renewal so that it adapts to any lifetime matters more than the number.

### We use a different certificate provider. Does this affect us?

Not the February date. The 100-day limit from March 15, 2027 will, if your certificates are public ones. Ask your provider how renewal will work, and automate it if you still do it by hand.
