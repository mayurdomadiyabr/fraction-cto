---
title: Should you charge customers in their own currency yet?
slug: charge-customers-in-second-currency
date: '2026-12-30T02:44:37.134Z'
category: Decisions
excerpt: >-
  Converting at checkout is quick. Setting real local prices touches billing,
  reports and refunds. How to pick, and what cannot be undone.
description: >-
  Automatic conversion or real local prices? What each costs, what breaks in
  your reports, and the billing choice you cannot undo later.
author: The founder of Fraction
readTime: 6
draft: false
---

If overseas buyers are few, let your payment provider convert the price at checkout and move on. Set real local prices, such as a round 45 euros in place of a converted 45.87, once one region is a meaningful share of sales and you are willing to maintain a second price list. The first is close to a setting. The second is a small project that reaches your invoices, your refunds and every revenue number you show anyone.

The mistake is to treat them as the same job, and to find the difference in your accounts at the end of the quarter.

## Option one: convert at checkout

You keep one price, in one currency. The buyer sees an amount in theirs.

Stripe's version is called [Adaptive Pricing](https://docs.stripe.com/payments/currencies/localize-prices/adaptive-pricing). According to its documentation, when I checked in December 2026:

- The buyer pays the conversion cost, 2 to 4 percent, built into the exchange rate they are shown. You pay nothing extra for the conversion.
- The amounts on your side stay in your own currency.
- A refund returns exactly what the customer paid, at the original rate.
- It covers subscriptions as well as single payments, with fewer payment methods for cross-border subscriptions.

There are exceptions, including some ways of building a custom payment form, so have your engineer read the restrictions for your setup. Other providers offer similar features on different terms.

What you give up is control of the number. A buyer in Germany sees 45.87 today and something else next month, and pays slightly more than your list price. For a 49 dollar tool that is rarely what loses the sale. For a 20,000 dollar annual contract, the buyer will ask for a proper quote anyway.

## Option two: real local prices

You decide that the plan costs 49 dollars, 45 euros and 39 pounds. The prices look deliberate, and they stay the same from month to month.

Technically this is not hard. In Stripe, one price can [hold an amount for each currency](https://docs.stripe.com/payments/checkout/localize-prices/manual-currency-prices). The work is in what follows from it:

- **You carry the exchange rate.** If the euro falls 8 percent against the dollar, you earn 8 percent less from the same customer until you change the price.
- **Everything attached to the price needs the same treatment.** Setup fees, add-ons, usage charges and fixed-amount discounts all need a value in every currency. Stripe's documentation notes that its checkout only shows the local currency when every item in the basket supports it, otherwise it falls back to the default.
- **Every future price change is multiplied.** Three plans, monthly and yearly, in three currencies is 18 numbers to keep in agreement.

## The part that cannot be undone

Before switching anything on, understand what your billing system fixes permanently. In Stripe, a customer's [default currency](https://docs.stripe.com/invoicing/multi-currency-customers) cannot be changed once set, and creating an invoice for them sets it. You also cannot change the currency of an existing subscription by swapping its price. You cancel it and start a new one.

So "we will move our European customers to euros in the spring" is not a bulk edit. It is a cancellation and a new subscription for each of them, with the renewal dates, credits and card details that go with it.

The practical consequence: apply local prices to new customers only, and leave existing ones where they are unless they ask. If a larger [pricing change](/post-pricing-change-engineering-project) is coming anyway, do both at once so that customers are disturbed a single time.

## What breaks inside your product

Search your code for the currency symbol. Every place that prints a dollar sign in front of a number assumes there is only one currency. Then check these four.

### Amounts stored without a currency

A column called `amount` holding 4500 is only clear while everything is in dollars. Store the currency code next to every amount, always. If you do only one thing from this post before you need it, do this one. It is cheap now, and it goes with storing [money in the right data type](/post-money-and-time-data-types).

### Currencies without cents

Japanese yen has no smaller unit in use, so 4500 means 4,500 yen, not 45. Code that divides everything by 100 will display a price a hundred times too small. Test with yen even if you do not plan to sell in Japan. It exposes the assumption quickly.

### Revenue totals

Someone's dashboard adds up all the amounts. With two currencies that sum is meaningless, and it will not look wrong, only slightly off. Decide the rule before launch: report in one currency, convert using a stated rate, and store the rate used. Otherwise last month's revenue changes each time you open the page.

Consider a hypothetical company with 200 customers at 49 dollars and 50 at 45 euros. If the dashboard ignores currency, it reports 12,050 in monthly revenue. At a rate of 1.10 the real figure is 12,275 dollars. Nobody notices a gap of that size until an investor recalculates it from the billing export.

### Limits and rules written as numbers

"Orders over 500 need approval" or "free shipping above 100" contain a hidden currency. List them.

## Currency is not tax

Charging in euros does not make you compliant with European VAT, and charging in dollars does not excuse you from it. The two are decided separately. If selling abroad is new for you, sort out who is responsible for the tax first, because the answer may change your payment provider. I compared the main routes in [merchant of record or Stripe Tax](/post-merchant-of-record-or-stripe-tax). Take advice from an accountant on your own situation.

## How I would decide

1. **Look at where failed and abandoned payments come from.** If buyers in one country reach checkout and leave, currency is one possible cause. Missing local payment methods is another, and it needs a different fix.
2. **Under about a tenth of new sales from outside your main currency:** convert at checkout. Look again in six months. That threshold is my judgment, not a benchmark.
3. **One region clearly growing:** add that one currency with real prices, for new customers. Not five currencies.
4. **Large contracts:** quote in the buyer's currency by hand if it helps to close the deal. A signed contract and a manual invoice need no engineering at all.

If you are not sure how deep the single-currency assumption goes in your code, a [technical teardown](/teardown) will find it. To talk through the choice first, [book a call](/book-a-call).

## FAQ

### Does showing local currency increase sales?

Payment providers say so, and it is plausible, but they also earn from it. Run it for one region and compare completed checkouts before and after. Do not budget for an increase you have not measured.

### Can we show local prices but charge in dollars?

You can, as long as the page says clearly that the charge will be in dollars and the local figure is approximate. Anything less clear leads to complaints when the card statement shows a different amount.

### How often should we update local prices?

Review them once or twice a year, or when the rate moves enough to matter to your margin. Changing them monthly removes the main benefit, which is that they stay still.

### Do we need bank accounts in each currency?

Not to begin with. Payments can usually be converted into your main currency when they are paid out, for a fee. A foreign currency account starts to make sense when you also have costs in that currency.
