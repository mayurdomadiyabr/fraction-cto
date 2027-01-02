---
title: Your agency bought the fonts and plugins. Are you licensed?
slug: agency-licenses-in-their-name
date: '2027-01-02T02:44:53.846Z'
category: Vendors
excerpt: >-
  Code ownership does not cover what your agency bought. How to list the fonts,
  photos and plugins in your product and get the licenses right.
description: >-
  Fonts, photos and plugins your agency licensed may not cover you. How to find
  them, what sellers allow, and what to fix before you part ways.
author: The founder of Fraction
readTime: 6
draft: false
---

Your agency probably licensed some of the fonts, photos, icons, themes and plugins in your product under its own account. When you part ways, the site keeps working, but some of those licenses may not cover you, and the paid plugins may stop getting updates. Before the last invoice is paid, ask for a list of every third-party item, who bought it, and proof that the license is in your company's name or was passed to you under its terms.

Founders usually check [who owns the code](/post-who-owns-your-code). That clause covers what the agency wrote. It does not cover what the agency bought, because nobody can hand you rights they never had.

## Why this is separate from code ownership

A typical product contains three kinds of material:

- **Work the agency made for you.** Your contract decides who owns it.
- **Open source.** You use it under its own license. That is a different check, covered in [the license list an investor will ask for](/post-open-source-license-diligence).
- **Things somebody paid for.** Typefaces, stock photos, icon sets, themes, plugins, templates, map styles, sound effects. Each came with terms tied to whoever bought it.

A sentence such as "all deliverables belong to the client" sounds as if it settles the third group. It cannot. If the license says the buyer may not transfer it, your contract with the agency does not change that.

## The rules really do differ by seller

This is the part people guess at, so here is what some sellers say in their own terms. Read the current version for anything you use, because terms change.

**Stock photos are often fine, once.** [Adobe Stock's license summary](https://stock.adobe.com/license-terms) lets the buyer transfer a standard license to a client or employer. It does not let them transfer it to more than one unless each is licensed separately. [iStock's agreement](https://www.istockphoto.com/legal/license-agreement) makes a similar exception for content bought on behalf of a client, if the buyer had the authority to agree to the terms for that client. So a photo bought for you is usually fine. A photo from the agency's own library that has appeared in four clients' sites needs a question.

**Themes and templates can be one client each.** The [ThemeForest license FAQ](https://themeforest.net/licenses/faq) says an agency may buy an item for a single client's finished product, and the license in effect passes to the client. It also says you cannot buy one WordPress theme and use it for more than one client.

**Fonts are the strict ones.** Some type foundries want the end client to hold the license. Production Type, for example, [advises](https://help.productiontype.com/docs/licensing/buying_on_behalf_of_others/license_transfer) that a client who needs to use the fonts get its own license, and prices by the number of employees at the company holding it. A license sized for a small studio may not fit you. Fonts released under the [SIL Open Font License](https://openfontlicense.org/) avoid most of this, which is a good reason to choose one early.

**Plugins may keep running and stop updating.** With Advanced Custom Fields PRO, a common WordPress plugin, the [vendor's FAQ](https://www.advancedcustomfields.com/resources/frequently-asked-questions/) says existing fields and their data keep working after a license lapses, but you need an active subscription to receive updates. That is the quiet failure: nothing breaks on the day the agency cancels, and months later you are running an old version with no easy way to patch it.

## How to find out what you have

You can do most of this in an hour, without an engineer.

1. **Ask the agency for the list.** One line per item: name, where it is used, who bought it, which account, when it renews, what it costs.
2. **Look at the site yourself.** Most browsers show which fonts a page uses in their developer tools. Ask the designer where each one came from.
3. **Open the plugin page in your CMS.** Look for a license key and the name or email it is registered to. If it is the agency's, write it down.
4. **Check your invoices.** "Third-party assets" or "software" on an old bill means you may already have paid for something that is not in your name.
5. **Search the code for license keys.** An engineer can do this in minutes. Charts, PDF tools, text editors and data grids are often commercial components.

The agency's answer tells you a lot. A tidy list within a day is a good sign. "We have a company license for all that" is not an answer to whether the license covers you.

## What to do with each item

Sort the list into four piles:

- **Passed to you or in your name.** Save the receipt and the license text in a shared folder. Done.
- **Transferable, but still in the agency's account.** Ask them to transfer it now. This is much easier while they still want your final payment.
- **Not transferable.** Buy your own. For most small items this is cheap compared with the argument.
- **Nobody knows.** Treat it as unlicensed. Replace it or buy it. A photo with no source is not worth defending.

Work in order of exposure: first anything customers see, such as fonts, logo and homepage photos, then plugins that handle logins, payments or personal data, because those are the ones where missing updates hurt.

Pay particular attention to your logo. If it was built from a stock template or uses a licensed typeface, find out now. ThemeForest's FAQ, for instance, warns that a customized stock logo is not exclusive to you and cannot be trademarked. That is a bad thing to learn from a trademark lawyer.

## Put it in the next contract

Four sentences prevent most of this:

- The agency will tell you before using any paid third-party item, with its price and license terms.
- Paid items are bought in your company's name, on your account, from the start.
- Where that is not possible, the agency buys a separate license for you and gives you the receipt.
- At handover you get a full list of third-party items. The final payment depends on it.

The same logic applies to hosting, domains and API accounts. If you are starting with someone new, set it up in [the first week](/post-first-week-with-a-new-agency-lock-these-down-before-code), when it costs nothing. If you are leaving, add the list to your [agency handoff plan](/post-agency-handoff-plan).

One fair point for the agency: some hold a studio-wide plan that costs them little and saves you money while you work together. That can be a good deal. You just need to know which items will need your own license on the day it ends, and roughly what they will cost.

## When it matters most

It rarely matters day to day. It matters in three moments: when a rights holder writes to you, when you sell or raise and someone asks you to confirm you have the rights to everything in the product, and when you change agencies and the old one closes its accounts. In all three, the email lands with you, not with the agency.

If a letter does arrive, do not ignore it and do not admit anything in a hurry. Ask for details, pull the receipt, and have a lawyer read it. This article is general information, not legal advice.

If you are about to change agencies and are not sure what you hold, a [technical teardown](/teardown) includes the accounts and components your product depends on, or [book a call](/book-a-call) and we can go through the list.

## FAQ

### Our contract says we own everything. Are we covered?

For what the agency created, probably. For what it licensed from someone else, only as far as that seller's terms allow. Get the list and check the paid items.

### Can the agency just share its license key with us?

Sometimes the terms allow it, often they do not, and it leaves you depending on their renewal either way. Get your own key for anything you plan to keep.

### Are free fonts and photos safe?

Free to download is not the same as free for commercial use. Keep a copy of the license next to the file, with the date and the page it came from.
