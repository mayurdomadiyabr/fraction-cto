---
title: 'Customers want custom fields. Build them, or keep saying no?'
slug: customers-want-custom-fields
date: '2026-12-30T02:44:36.754Z'
category: Decisions
excerpt: >-
  How to tell a real need for custom fields from a missing feature, what a small
  first version includes, and where the cost hides.
description: >-
  When a B2B product should add custom fields, how to store them in Postgres,
  what a first version needs, and what to leave out.
author: The founder of Fraction
readTime: 6
draft: false
---

Build custom fields when several customers ask to store different things on the same record, and none of those things change how your product behaves. If they are all asking for the same field, add that field properly instead. If they want the value to trigger something, you are being asked for a feature, and a custom field will only disguise it. A small first version is a modest project, but every screen, export and report that touches the record has to learn about it.

The request usually sounds harmless: "Can we just add a cost centre to each order?" You say yes to one customer, then no to the next, and six months later the orders table has columns that only one company uses.

## Three requests that sound the same

Write down the last ten requests and sort them into these groups before anyone designs anything.

### Everyone wants the same field

Four customers ask for a purchase order number. That is not a custom field, it is a gap in your product. A real column can be validated, shown in the right place, printed on the invoice and searched. Adding it is normally less work than building a system for adding it.

### Everyone wants a different field

One customer wants a cost centre, another a site code, a third a contract renewal month. Nobody else would understand the field, and your product has nothing to do with the value except store it and show it back. This is the honest case for custom fields.

### The field is meant to do something

"We need a priority field, so urgent orders go to the top and the manager gets an email." The field is the small part. The sorting and the email are the request. If you give this customer a custom field called Priority, they will be back within a week asking why nothing happens when they set it to High.

## The shortcuts that hurt later

Two patterns show up when a team says yes without deciding.

**A column per customer.** The table gains `acme_cost_centre` and `site_code_2`. Each new one needs a database change and a release, and nobody dares remove any. It is a small version of the problem in [building code for one customer](/post-customer-specific-code).

**One notes box used for everything.** Customers type "CC: 4471" into the notes field, and then ask why they cannot filter by it. This is actually a useful signal. If you search your notes field and find the same patterns repeated, you have found the demand without a survey.

## How to store them without regret

For most early products on PostgreSQL, two pieces are enough:

1. **A definitions table.** One row per field per customer: which record type it belongs to, its label, its type, whether it is required, its display order, and a permanent internal key that never changes when the label does.
2. **One `jsonb` column on the record itself**, holding the values against those internal keys.

PostgreSQL's own [documentation](https://www.postgresql.org/docs/current/datatype-json.html) recommends `jsonb` over plain `json` for most applications, because it is faster to process and can be indexed. It also carries a caution worth knowing: updating any part of the document locks the whole row, so the documents should stay a manageable size. For a couple of dozen short values that is no concern. It is a reason not to let the column turn into a place where whole workflows are stored.

The older alternative is a table with one row for every value of every field. It works, but showing a list of 50 orders with six custom fields means gathering 300 extra rows and folding them back together. Choose it only if your engineer has a specific reason.

The permanent key matters more than it looks. If values are stored under the label, then renaming "Cost centre" to "Cost center" orphans every value already saved.

## What the first version needs

Keep the types short: text, number, date, yes/no, and pick from a list. Those five cover most of what people ask for. Then check each of these, because this is where estimates go wrong:

- **Create, edit and view screens** show the fields in the order the admin chose.
- **The list view** can show them as columns and filter by them. Without this, customers cannot find anything by the value they asked you to store.
- **Export** includes them, with the label as the column heading. If you already offer a [full data export](/post-customer-data-export-build-before-asked), an export that silently drops custom fields is no longer full.
- **Import** can fill them in, since customers will arrive with a spreadsheet of existing values.
- **The API** returns them, if you have one.
- **Validation happens on the server.** A number field must refuse "about 40", whichever route the value came in by.
- **Only admins define fields.** Otherwise you get "Region", "region" and "Region (new)" in the same month.

Also set a limit from day one, such as 25 fields per record type. You can raise a limit whenever you like. Introducing one after a customer has made 140 is a hard conversation.

If the estimate you get covers only the form, ask about the other six lines before you agree to it.

## Decide what deleting means

An admin will delete a field that has two years of values in it. The safe behaviour is to archive: hide the field everywhere, keep the values, and allow it to be restored. Changing a type is similar. Turning text into a number is not a simple switch when some of the existing values are "N/A", so in the first version, do not allow it. Ask people to create a new field instead.

## What to leave out

- **Formulas** that calculate one field from others.
- **Conditional fields** that appear when another field has a certain value.
- **Per-field permissions**, so that only finance can see one of them.
- **Automation** that runs when a value changes.

Each is reasonable on its own. Together they are a different product: a form and workflow builder. If customers keep asking for these, stop and decide on purpose whether you want to be in that business.

## Is it something you charge for?

Many B2B products put custom fields on a higher plan, and that can be sensible, since bigger customers are the ones who need them. Be careful about the case where a small customer needs one field to use the product at all. Putting that behind an upgrade reads as a penalty. A free allowance of a few fields, with more on a higher plan, avoids the argument.

A useful test before building: ask three of the customers who requested it what they would do with the value once it was saved. If the answer is "filter a list" or "it needs to be on the export", build it. If the answer is a story about what should happen next, you have learned something better than a field name.

If you have an estimate for this and cannot tell whether it is honest, [book a call](/book-a-call) and we can go through it. If the orders table already has a dozen one-customer columns, a [technical teardown](/teardown) will show how far that pattern has spread.

## FAQ

### Can we move the existing one-customer columns into custom fields?

Usually yes. Create the definitions, copy the values across, change the screens to read from the new place, and remove the old columns only after a few weeks without trouble. Check first that no report or integration reads the old columns directly.

### Will custom fields slow the product down?

Showing them will not. Filtering a large table by them can, unless the values are indexed. PostgreSQL supports indexes on `jsonb`, so ask how filtering will be tested against your largest customer's data, not a demo account.

### Should our own reports use custom fields?

Avoid it. If you find yourselves reporting on a custom field across many customers, that field has earned a real column.

### What if a customer puts sensitive data in one?

They might, and you will not know from the label. Treat custom field values with the same care as the rest of the record: keep them out of logs, and include them when a customer asks you to delete their data.
