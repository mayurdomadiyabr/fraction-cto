---
title: Your agency estimates in story points. Ask for dates and money
slug: agency-story-point-estimates
date: '2026-12-04T02:38:05.664Z'
category: Vendors
excerpt: >-
  89 points at 21 a sprint tells you nothing about cost or launch date. Here is
  how to turn points into commitments.
description: >-
  Story points help a team plan, not a client budget. How to get date ranges and
  cost ranges from an agency that reports velocity.
author: The founder of Fraction
readTime: 5
draft: false
---

Your agency sends a sprint plan that says the next release is "89 points" and the team does "21 points a sprint". You nod, and you still do not know when it ships or what it costs. That is not because you are non-technical. Story points were designed to help a team plan its own work, not to give a client a date or a price. Keep them if the agency likes them, but ask for the two things you can actually hold a vendor to: a date range with a confidence level, and a budget range tied to scope.

This post is for founders paying an agency or contract team on time and materials. It covers what points are for, why they fail as a commercial measure, and the questions that turn a point count into a commitment.

## What story points are, and what they are not

Story points are a relative sizing unit. A team says "this is about twice as big as that", gives the bigger thing more points, and over a few sprints learns roughly how many points it finishes per sprint. That rate is called velocity.

Worth knowing: the [Scrum Guide](https://scrumguides.org/scrum-guide.html) does not require story points at all. Scrum.org has a post titled [Myth 9: Story Points are required in Scrum](https://www.scrum.org/resources/blog/myth-9-story-points-are-required-scrum) making the same point. Points are one team habit among several. So when an agency says "that is how agile works", it is describing its preference, not a rule.

Points are useful inside a stable team. They are weak outside it for three reasons.

### Points are not comparable across teams

One team's 5 is another team's 13. You cannot benchmark your agency's velocity against anything, including its own quote from a different team.

### Points inflate without anyone lying

When velocity becomes the number the client watches, estimates drift upward. Nobody has to be dishonest. A team that sizes a task a bit larger each time looks faster on the chart, while the product moves at the same pace.

### Points hide the money

You pay for hours or for people-months, not points. If 21 points a sprint costs you a fixed team rate, then a rising point count with a flat velocity is a rising bill, and the chart will not show it.

## The two numbers you should ask for instead

Ask the agency to translate the plan into terms that appear in your bank account and your investor update.

### A date range with a confidence level

Not "end of March". Ask for "70% confident by mid-March, 90% confident by mid-April". The range tells you how much the team actually knows. A narrow range on new work is a warning sign, not a comfort. A team that has done the work before can give you a tight range; a team guessing should give you a wide one and say so.

### A budget range tied to a named scope

Ask what the release costs at the low and high end of that date range, and which features are in it. Then ask which features would be cut first to land at the low end. That conversation is where you find out what the agency thinks is risky.

Combined, these give you something to manage against. If the agency hits the 70% date, good. If it slips past the 90% date, you have a real conversation to have, and we cover how to read that in [what a repeatedly missed deadline tells you](/post-agency-missed-deadline).

## Questions that turn points into commitments

Use these in your next planning call. You do not need to argue about the method, only ask for outputs.

1. **What has your actual velocity been over the last four sprints, and how much does it vary?** A team that swings from 12 to 30 cannot give you a tight date.
2. **How many of the 89 points are on work nobody has scoped in detail yet?** Big unsized items are where schedules go to die.
3. **What does one sprint cost us, all in?** Divide by velocity and you have a rough cost per point, which makes scope trade-offs concrete.
4. **What would push this to the 90% date?** The answer is the agency's real risk list.
5. **What shipped to users last sprint?** Points completed and features in production are different things. If you keep hearing the first and not the second, read [status reports that look busy](/post-agency-status-report-theater).

### Illustrative example

This is a composite of several engagements. A seed-stage founder pays an agency a fixed team rate of USD 24,000 per two-week sprint. The release is sized at 89 points, velocity is 21, so the agency says "about four sprints". The founder asks question 2 and learns that 34 of the 89 points are a single integration nobody has looked at. Question 1 shows velocity has ranged from 14 to 26.

Redone honestly, the plan reads: 70% confident in five sprints, 90% in seven. That is USD 120,000 to 168,000, not the USD 96,000 the founder had in a board slide. The founder cuts the integration to a manual export for launch, which brings the 90% case back to five sprints. No method changed. The founder simply asked for numbers that map to money and time.

## When points are fine

If you have an in-house team, a stable crew, and you use points only to help the team decide what fits in a sprint, they can work well. The problem is only when points become the contract language between you and a vendor. Your contract should talk about scope, dates, rate, and a cap. If your agency works on open-ended time and materials, put a ceiling on it; [time and materials with no ceiling](/post-agency-time-and-materials-cap) explains how.

## FAQ

### Should I ban story points in my agency contract?

No. Let the team plan however it likes. Just make sure the contract and your reporting use dates, scope and money, not points.

### Is velocity a good measure of agency performance?

Not on its own. Velocity measures what the team estimated and finished, in its own unit. Features in production, defects found after release, and spend against budget tell you more.

### What if the agency refuses to give date ranges?

Ask why. Any team with a few sprints of history can produce a range. Refusing usually means it does not trust its own estimates, which is useful to know before you sign the next phase.

### How wide should a date range be?

For work the team has done before, a range of a couple of weeks is normal. For a new product or an unscoped integration, the high end can be 50% or more beyond the low end. Treat these as rules of thumb, not standards.

If you want a second opinion on an agency plan before you commit the next tranche of budget, [book a call](/book-a-call), or start with a [teardown](/teardown) of the plan and the codebase behind it.
