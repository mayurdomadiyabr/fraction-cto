---
title: 'The tech reps in your round documents: what engineering must disclose'
slug: technical-reps-and-warranties-raise
date: '2026-12-05T02:59:48.032Z'
category: Fundraising
excerpt: >-
  Your stock purchase agreement makes promises about your code. Here is what
  goes on the disclosure schedule and where the facts hide.
description: >-
  What the IP, open source, security and systems reps in a venture SPA ask, and
  how engineering gathers the facts for the disclosure schedule.
author: The founder of Fraction
readTime: 7
draft: false
---

The stock purchase agreement for your priced round contains a set of promises about your technology. They are called representations and warranties, and the company makes them to the investors in writing. Anything that is not true has to be listed on a disclosure schedule, or the company has made a false statement in a signed contract. Your lawyer drafts the schedule. Only your engineering team knows what goes on it.

I have sat on the engineering side of this more times than I can count. The pattern is always the same: the lawyer sends a schedule template two weeks before closing, the founder forwards it to whoever runs engineering, and that person fills it in from memory on a Friday night. That is how companies end up promising things that are not quite true. This post covers what the technical reps usually ask about, where the real answers hide in your codebase and accounts, and how to prepare without a fire drill.

This is not legal advice. Your counsel owns the wording. My point is narrower: the facts that go into the schedule come from engineering, and they should be gathered on purpose.

## What the technical reps usually cover

Most US venture rounds start from the National Venture Capital Association model documents, and the model stock purchase agreement has a long intellectual property representation. Firms edit it, but the shape is familiar. In plain terms, the company is usually asked to confirm some version of the following.

### The company owns or has the right to use its IP

Every person who wrote code, designed the product or contributed to it has assigned their rights to the company. Founders, employees, contractors, agencies, that freelancer from the first month. If someone did not sign an assignment, that is a disclosure item, and usually a closing condition to fix. I covered how to close that gap in [getting IP assignments clean before a raise](/post-ip-assignment-raise).

### Open source use does not put proprietary code at risk

The NVCA form has a specific open source representation. Its 2020 revision narrowed it toward licenses that would impose significant obligations, such as having to release your own source code, rather than a list of every package you import. The intent is to surface copyleft exposure in what you ship. Your dependency manifest and how you distribute the product are the inputs. The [open source license diligence](/post-open-source-license-diligence) post walks through the licenses that matter.

### No infringement, no claims

The company is not aware of infringing anyone else's IP, and nobody has sent a letter claiming it does. That includes the cease-and-desist about your product name that the founder answered from a personal inbox and forgot.

### Security and data

Newer versions and many investor edits include representations about information security and personal data: no material breaches, compliance with your own privacy policy and applicable law, reasonable security measures. If you have had an incident, it belongs on the schedule.

### Sufficiency of systems

Some agreements add a rep that the company's IT systems are adequate for the business as run, and that there have been no material failures. Your outage history is the evidence here.

## Where the real answers hide

The honest answer to each rep lives in places that founders rarely look at together. When I prepare a schedule with a client, these are the sources I pull, in this order.

**Contributor list versus signed agreements.** Export every author from your git history across all repositories, including archived ones and the agency's repository you never migrated. Map each to a person and each person to a signed agreement. In practice the list of git authors is always longer than the founder's memory of who worked on the code. Bots and CI accounts drop out quickly. Humans with no paperwork are the item.

**The dependency tree, not the top-level manifest.** Generate a full license report for production dependencies, including transitive ones. Flag strong copyleft licenses (GPL, AGPL) and anything unknown. Then answer the question that actually matters for most SaaS companies: do you distribute this code to customers, through an on-premise build, a desktop app, a mobile app or an SDK? AGPL in a hosted service and GPL in a shipped binary are different conversations.

**Third-party code pasted in.** Licenses also attach to snippets. Search for copied blocks with headers from other projects, vendored libraries in a `vendor` or `lib` folder, and AI-generated code that reproduced something verbatim. The last one is newer and harder to detect, which is why some investors now ask about it directly.

**Incident and support history.** Your incident channel, your status page history, support tickets that mention data exposure, and any notification letters you sent. A security event you handled well is a disclosure item, not a secret. One you handled badly and did not record is the real risk.

**Privacy policy versus actual behavior.** Read your privacy policy line by line and check each claim against the code. If it says you delete data after 30 days and nothing deletes anything, that gap is a compliance rep problem. See [when your privacy policy and code disagree](/post-privacy-policy-code-mismatch).

**Letters and threats.** Ask the founders directly, in writing, whether anyone has ever claimed infringement or asked you to stop using a name, a library or a design. Check legal@, info@ and the founders' personal inboxes.

## How the schedule actually gets written

A good disclosure schedule is specific and boring. It does not say "the company uses various open source components." It says which component, under which license, used how. Specific disclosure protects the company, because a fact disclosed against a rep is generally not a breach of it. Vague disclosure protects nobody.

Here is the working order I use, about two to three weeks before the expected closing.

1. **Get the draft reps early.** Ask counsel for the representations section as soon as the term sheet is signed, not with the closing set. Engineering needs the exact wording, because "knowledge" qualifiers and materiality thresholds change what has to be listed.
2. **Assign one owner per rep.** Usually the technical lead takes IP ownership, open source and systems; whoever runs security takes data and incidents. One named person, not "engineering".
3. **Pull the evidence, then write.** Run the contributor export and license report first. Write the schedule from the outputs, not from memory.
4. **Fix what is cheap before you disclose it.** A missing assignment from a former contractor is often one signature away. A GPL library in a shipped desktop build may be a swap of one dependency. Fixing beats disclosing, as long as the fix is real.
5. **Disclose what you cannot fix.** An old breach, an unsigned agreement from a contractor who cannot be reached, a copyleft dependency you cannot replace before closing. List it plainly and let counsel negotiate.
6. **Keep the evidence.** Save the exports, the license report and the signed agreements in your data room. The same questions come back at the next round and in any acquisition. The [technical data room](/post-technical-data-room) post lists what belongs there.

## A worked example

An illustrative composite, not a single client. A 14-person B2B SaaS company is closing a Series A. The draft schedule from the founder says "None" under open source and IP ownership.

The contributor export finds 23 human authors. Three have no assignment on file: an early contractor, a design agency that also committed frontend code, and an intern from two summers ago. Two sign within a week. The agency's contract has an assignment clause that only covers "deliverables accepted in writing", which counsel flags; it is disclosed and a confirmatory assignment is requested as a post-closing covenant.

The license report finds one AGPL package in an internal admin tool, not shipped to customers, and one GPL library inside the Windows desktop agent that enterprise customers install. The admin tool is disclosed with a note on how it is used. The desktop library is replaced with a permissively licensed alternative before closing, which took an engineer four days.

The incident review finds a 2025 misconfigured storage bucket that exposed support attachments for about six hours. It was fixed, but no record of the assessment exists. It is disclosed, and the team writes the assessment after the fact.

Total effort: roughly five engineering days and two founder days. The alternative was signing "None" three times.

## FAQ

### Do I really need to read the reps myself, or is that the lawyer's job?

The lawyer owns the language and the negotiation. You own the facts. If you have not read the representations your company is making about its code, you cannot know whether they are true. Read the IP, privacy, security and systems sections at least.

### What happens if a rep turns out to be false after closing?

It depends on the agreement. In many venture deals the remedies are limited compared with an acquisition, but a known false statement damages trust with your board on day one and can carry legal exposure. In an acquisition, reps are usually backed by indemnities and escrow, and errors cost real money. Treat the venture schedule as practice for that one.

### Should we disclose things that seem trivial?

Ask counsel where the materiality line sits, then err toward listing. A one-line disclosure costs nothing. A missed one that later matters is the expensive version.

### Can a fractional CTO prepare this?

Yes, and it is a good use of senior time because it is short, high-stakes and mostly judgment about what matters. If you want help preparing the engineering side of a raise, [book a call](/book-a-call), or see how a [technical teardown](/teardown) surfaces the same issues before an investor finds them.
