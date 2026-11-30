---
title: Do you need a data protection officer yet?
slug: data-protection-officer-yet
date: '2026-11-30T02:37:08.420Z'
category: Knowing when
excerpt: >-
  Most startups do not legally need a DPO. Here is when the GDPR, UK GDPR and
  India's DPDP Act say you do, and what to do instead.
description: >-
  When GDPR Article 37 requires a data protection officer, the EU representative
  duty founders miss, and what to answer on questionnaires instead.
author: The founder of Fraction
readTime: 7
draft: false
---

A customer security questionnaire arrives with a line that stops you: "Name and contact details of your Data Protection Officer." You have twelve people, no lawyer on staff, and nobody with that title. The question underneath is whether you are breaking the law, or whether you just have a gap in a form.

The short answer: most early-stage startups are not legally required to appoint a data protection officer under the EU or UK GDPR. The duty applies when your core business involves large-scale, regular and systematic monitoring of people, or large-scale processing of sensitive data such as health records. What almost every startup does need is a named person who owns privacy, and a clear answer to give when a customer asks.

This is a practitioner's view, not legal advice. If you are close to the line, pay a privacy lawyer for an hour. It is cheap compared with getting it wrong.

## When the law actually requires a DPO

Article 37 of the GDPR sets three triggers. The UK's regulator, the ICO, applies the same tests under the UK GDPR in its [guidance on data protection officers](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-officers/). You must appoint one if:

1. You are a public authority or body.
2. Your core activities require regular and systematic monitoring of individuals on a large scale.
3. Your core activities involve large-scale processing of special category data (health, biometrics, religion, sexual orientation and similar) or data about criminal convictions.

Two phrases do all the work: "core activities" and "large scale". Neither is defined precisely in the regulation, and that is where founders get confused.

### What "core activities" means

Core activities are what your business exists to do, not the support functions around it. Paying staff, running a CRM, sending a newsletter and doing standard IT support are ancillary. Every company does those. They do not trigger the duty on their own.

So a project management tool that stores customer names and emails is not doing monitoring as a core activity. A product whose value is tracking people's behaviour, location or health is a different story.

### What "large scale" means

The European regulators' guidance on DPOs points at the number of people affected, the volume and range of data, how long processing lasts, and its geographic reach. There is no headcount threshold. A hospital processing patient records is large scale. A single doctor's practice is usually not.

For a startup, the honest test is this: if your product's main job is watching what people do, or handling their sensitive data, and you do it for thousands of people across regions, assume you are in scope and get advice.

## Three quick examples

These are illustrative composites, not legal rulings.

| Company | What it does | DPO required? |
|---|---|---|
| B2B invoicing tool, 300 business customers | Stores contact names, emails, invoice data | Usually no. Processing is not monitoring or sensitive data at scale. |
| Consumer fitness app, 200,000 users | Tracks location, heart rate, sleep | Very likely yes. Health data at scale is the core product. |
| Ad-tech startup building behavioural profiles | Tracks browsing across sites | Very likely yes. Systematic monitoring at scale is the business. |

The middle cases are where advice is worth paying for: a mental health journaling app with a few thousand users, an HR platform that stores sickness absence, a security product that logs employee activity for customers.

## The obligation people miss: an EU or UK representative

Many founders outside Europe skip a different duty that is easier to trigger. Under Article 27 of the GDPR, a company with no establishment in the EU that offers goods or services to people in the EU, or monitors their behaviour, generally has to appoint a representative in the EU. The UK GDPR has a mirror requirement for the UK.

There is an exemption for processing that is occasional, low-risk and does not involve sensitive data at scale. A US or Indian SaaS company actively selling to European customers often does not fit that exemption comfortably. A representative is not a DPO. It is a point of contact for regulators and individuals, and several firms provide the service for a modest annual fee.

If you sell to EU customers from outside the EU, ask about this before you worry about a DPO.

## India and the DPDP Act

If you process personal data in India, the Digital Personal Data Protection Act 2023 has its own model. Only companies the government designates as Significant Data Fiduciaries must appoint a data protection officer, and that person must be based in India. Designation depends on factors such as the volume and sensitivity of data and risk to individuals.

The [DPDP Rules notified in November 2025](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf) phase in most obligations over 18 months. For a typical early-stage company the near-term work is notices, consent, security safeguards and breach handling, not a DPO appointment.

## What to do if you do not need one

Not being legally required does not mean doing nothing. Customers, investors and acquirers still want to know who owns privacy.

### Name a privacy owner

Pick one person, usually the CTO, a senior engineer or the COO, and make them accountable. Give them a shared inbox such as privacy@yourcompany. When a questionnaire asks for a DPO, answer truthfully: "We are not required to appoint a DPO under Article 37. Our privacy lead is [name], reachable at privacy@." Procurement teams accept that answer far more often than founders expect.

Do not call that person a DPO if they are not one. A voluntary DPO appointment has to meet the full requirements of the regulation, including independence and reporting to the highest level of management, and a title that does not match reality creates more risk than it removes.

### Do the basic paperwork

A short record of what personal data you hold, why, where it lives and who processes it on your behalf. This is the document that makes every later question easy, including the ones that come up in [customer data location questions during diligence](/post-customer-data-location-diligence). Pair it with a [data retention policy](/post-data-retention-policy-yet) so you can say how long you keep things.

### Check that your policy matches your code

The commonest real privacy failure we see is not a missing DPO. It is a privacy policy that promises something the product does not do, such as deleting data on request when nothing is actually deleted. See [when your privacy policy promises what your code does not](/post-privacy-policy-code-mismatch).

## Signs you need one, or an outsourced one, soon

- You are launching a feature that tracks location, health or behaviour as the main value.
- A large enterprise or healthcare customer requires a DPO contractually.
- You are raising and diligence is asking detailed privacy questions you cannot answer.
- Your user base in the EU or UK is growing fast in a sensitive category.

In those cases an outsourced DPO service is common and usually cheaper than a hire. The person needs real expertise and independence, so a founder wearing the hat rarely works.

## FAQ

### Can the CTO be the DPO?

Usually not a good idea. A DPO must not have a conflict of interest, and the person deciding how data is processed is the classic conflict. Regulators have taken that view in enforcement. A CTO can be the privacy lead when no DPO is required.

### What happens if we needed a DPO and did not have one?

It is a breach of the GDPR and can lead to fines, though regulators typically act on wider failures rather than the missing appointment alone. The bigger practical cost is losing deals because you cannot answer procurement.

### Does having a DPO make us compliant?

No. A DPO advises and monitors. The company is still responsible for doing the work: notices, lawful basis, security, retention and handling requests.

### Should we just appoint one to look mature?

Only if you can meet the requirements. A real outsourced DPO is fine. A title given to someone without the independence or expertise is worse than an honest "not required, here is our privacy lead".

## What to do this week

Write two sentences: whether any of the Article 37 triggers apply to your core product, and who your privacy lead is. If you sell to Europe from outside it, check the representative duty. If you are unsure on any of it, book an hour with a privacy lawyer.

If privacy questions are starting to slow down sales or a raise, that is often a sign the technical side needs an owner. A [technical teardown](/teardown) maps where your data lives and what you would need to say in diligence, and you can [book a call](/book-a-call) to talk it through.
