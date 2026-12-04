---
title: Copilot code review billing moves to your org on December 30
slug: copilot-code-review-org-billing-december
date: '2026-12-04T02:41:58.130Z'
category: Vendors
excerpt: >-
  From December 30, unset Copilot code review billing defaults to the
  repo-owning org. Pick Member or Organization on purpose first.
description: >-
  GitHub defaults Copilot code review billing to the repository-owning org on
  Dec 30, 2026. Who is affected and the 7-step checklist.
author: The founder of Fraction
readTime: 6
draft: false
---

On December 30, 2026, GitHub changes who pays for Copilot code review in organizations that never made a choice. If your org has Copilot Business or Enterprise, AI Credits paid usage turned on, and the billing setting left at its default, reviews requested by licensed members will be billed to the organization that owns the repository instead of drawing on each member's Copilot allowance. That can raise your bill with no new seats and no new tools. The fix takes two minutes: decide which option you want and save it before the date.

This post is for founders whose code lives in a GitHub organization they pay for, especially if contractors or an agency also work in those repositories. It covers what is changing, who it touches, and a short checklist to run this month.

## What GitHub announced

In a [November 25 changelog post](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization), GitHub said that for organizations and enterprises on Copilot Business or Copilot Enterprise, an unset code-review billing setting will default to Organization from December 30, 2026. Today an unset setting behaves as Member.

The two options were introduced in an [October 8 changelog post](https://github.blog/changelog/2026-10-08-copilot-code-review-new-organization-billing-options-and-controls), under a setting called "Choose how members with a Copilot license are billed":

- **Member.** A review uses the requesting member's own Copilot entitlement. If that member's quota is used up, the review fails.
- **Organization.** A review is billed to the organization that owns the repository. This requires AI Credits paid usage on the org, and GitHub says you can optionally set a budget.

The November post adds the important caveats. If you already saved a choice, it stays. Accounts without AI Credits paid usage enabled, with a billing lock, or with no billable customer will be set to Member rather than Organization. And in GitHub's own words, organization billing "can increase your organization's spending". GitHub gives no price or usage estimate.

## Why this matters more than it sounds

On its own, "reviews keep working when a quota runs out" sounds like a feature. For a small company it is two things worth thinking about.

### Spend moves from capped to metered

Under Member billing, each person's usage is bounded by their seat. Under Organization billing, review usage beyond those allowances becomes paid usage on the org. A team that leans on automatic reviews, or an engineer who requests a review on every push, now generates metered spend instead of hitting a wall. That is the same pattern we described in [the AI coding tool bill](/post-ai-coding-tool-bill): the cost stops being a seat count and starts being a usage curve.

### It stacks on top of Actions minutes

This is not the first code-review billing change this year. GitHub's [April 27 changelog](https://github.blog/changelog/2026-04-27-github-copilot-code-review-will-start-consuming-github-actions-minutes-on-june-1-2026/) said that from June 1, 2026, each Copilot code review on a private repository also consumes GitHub Actions minutes, because the review runs on Actions runners. Public repositories are unaffected. So on a private repo, a review can now cost AI Credits and Actions minutes. If you have not looked at your Actions usage since June, look at both together.

## Who is affected

Run through these quickly. If none apply, you can stop reading.

### You are on Copilot Business or Enterprise in an organization

Individual Copilot Pro plans are not part of the default change. The change is about organizations and enterprises.

### You have AI Credits paid usage enabled

If paid usage is off, GitHub says the default falls back to Member. Many small teams turned paid usage on at some point to unblock one person and forgot about it. Check.

### You never saved a choice

If someone already chose Member or Organization, nothing changes on December 30. If the setting still reads "Default (Member)", it is yours to decide.

### Contractors or agency engineers work in your repos

The new default bills the organization that owns the repository. If your agency's engineers request reviews in your repos, the billing question is about your org, not theirs. GitHub also added a control in October, "Only allow Copilot code review to be triggered by authorized users", which limits review requests to people whose Copilot license comes from your org or enterprise. Personal licenses then cannot trigger reviews in your repos. Whether you want that depends on whether you want outside licenses doing work on your code at all, which ties into [who owns AI-written agency code](/post-agency-ai-code-ownership).

## What to do before December 30

This is the checklist we use with clients. It fits in a short meeting.

1. **Open the setting.** In organization settings, go to Copilot, then Policies, and find "Choose how members with a Copilot license are billed". If your enterprise manages the setting, an enterprise owner has to make the choice.
2. **Decide on purpose.** Pick Member if you want spend capped per seat and accept that reviews fail when a quota runs out. Pick Organization if reviews are part of your merge process and a failed review blocks work. Either is defensible. Leaving it unset is the only bad answer.
3. **If you pick Organization, set a budget.** GitHub says a budget is optional. Make it not optional for you. Pick a monthly number you would be comfortable explaining and get an alert well before it.
4. **Check paid usage.** Confirm whether AI Credits paid usage is on and who turned it on. If nobody can explain why it is on, that is its own finding.
5. **Look at Actions minutes for private repos.** Since June, reviews consume them. Compare a month before June with a month after.
6. **Decide on outside licenses.** Turn on "Only allow Copilot code review to be triggered by authorized users" if you want only licenses you pay for, and control, reviewing your code.
7. **Write the decision down.** One line in whatever you use to track tools: date, option chosen, budget, owner. Next year someone will ask why the bill moved.

## An illustrative example

This is a composite, not a single client. A 12-person seed-stage startup has nine Copilot Business seats and an agency with three engineers working in the same private repositories. Automatic Copilot review runs on every pull request. Paid usage was turned on in the summer when one engineer kept running out of quota during a crunch.

Nobody saved a code-review billing choice. After December 30, every licensed member's review in the startup's repos bills to the startup's org, review runs keep consuming Actions minutes on private repos, and there is no budget set. The founder finds out from a January invoice.

The two-minute version: the CTO opens Copilot policies in mid-December, picks Organization because reviews gate merges, sets a monthly budget with an alert at half of it, turns on the authorized-users control so only seats the startup pays for can trigger reviews, and switches automatic review from every push to ready-for-review pull requests only. Same workflow, a known ceiling.

## The broader pattern

This is a small change, but it is a pattern we keep seeing with AI tools in 2026: the default moves from a fixed seat price toward metered usage, often announced in a changelog most founders never read. Each change is reasonable. Together they make engineering tool spend drift. We go through how to keep a handle on it in [the engineering tool bill nobody owns](/post-engineering-tool-bill), and [code review itself](/post-when-does-your-team-need-code-review) is worth a fresh look if an AI reviewer has quietly become your main one.

## FAQ

### What happens if I do nothing?

If you are on Copilot Business or Enterprise with AI Credits paid usage enabled and no saved choice, code reviews by licensed members bill to the repository-owning organization from December 30, 2026.

### Does choosing Member now lock it in?

Yes. GitHub says a saved choice of Member stays in effect after the default changes.

### Will reviews stop working if I choose Member?

Only when a member's quota is used up. GitHub says the review then fails.

### Do public repositories cost Actions minutes for reviews?

No. GitHub's April changelog says Actions minutes stay free for public repositories. The minutes charge applies to private repositories.

### Does this affect individual Copilot Pro users?

The December default change is described for organizations and enterprises on Copilot Business or Enterprise. Individual plans are not part of it.

If your tool and AI spend has drifted and you want a second pair of eyes on it, start with a [teardown](/teardown), look at how our [pricing](/pricing) works for short engagements, or [book a call](/book-a-call).
