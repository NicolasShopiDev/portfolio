---
pair: moneda-cambia-checkout-shopify
title: "The cart was in euros. Why did the currency change?"
seoTitle: "Why Currency Changes at Shopify Checkout"
description: "Reproduce a Shopify Markets currency change and find out whether it happens when the buyer enters a shipping destination or picks a payment method."
keyword: Shopify checkout currency changes
date: '2026-12-17'
tags: ['Shopify', 'Markets']
faq:
  - q: "Can entering an address change the currency?"
    a: "Yes. Shopify documents this for physical goods when local currency restrictions apply."
  - q: "Will changing the theme’s currency symbol fix it?"
    a: "Check the currency on the final total and what the payment method supports. The product page symbol describes what that screen displays."
  - q: "What should I record to reproduce it?"
    a: "Storefront country, destination, payment method, and currency and amounts before and after the change."
cta:
  heading: "Review my markets"
  text: "Send the journey and the first screen where the result changes."
  label: "Review my markets"
---

If checkout changes currency, record when it happens. If the switch follows the shipping address, check the destination market. If it coincides with choosing a payment method, check what that gateway supports. “It went from 45 to 60” leaves plenty to investigate.

## Follow the currency from product page to final total

Use one physical product and a small basket. Record storefront country, item price and currency code. Write EUR, USD or CAD. A lonely dollar sign can start a lively debate without yielding much of a diagnosis.

Next, note the total before and after entering the address. Record item and shipping amounts separately. If the total changes, compare currency codes first and then locate the line that moved.

## Change only the destination

In a hypothetical example, a shopper browses the Spanish market in EUR and sends a gift to the US. Assume the store sells in USD for that market and local currency restrictions apply. Shopify documents that with Shopify Payments or Adyen and access to one-page checkout, the destination can switch the order to the settings for its market. A fixed price configured there can also apply. The documented restriction requires physical goods with a shipping address. [Shopify’s local currency checkout restrictions](https://help.shopify.com/en/manual/international/pricing/checkout-restrictions).

First test a destination matching the country shown in the storefront. Repeat with another supported destination while keeping product and quantity fixed. If the change only occurs when entering the second country, you have a testable hypothesis. Check which currency that market uses and which price it sets for the item.

## Repeat with the actual payment method

Keep destination and market fixed, then check the final amount when selecting the method the customer used. Shopify distinguishes the displayed currency from the currency supported by the processor. Its documentation says a processor other than Shopify Payments or Adyen charges in the store’s default currency. Check the terms for the specific payment method in your configuration as well. [Shopify’s international payments guide](https://help.shopify.com/en/manual/international/payments).

Make the first comparison before confirming payment. If you need to verify a charge, prepare a controlled test. Screens captured before confirmation usually suffice to reproduce the issue.

## Leave a comparison someone else can repeat

- **Context** — Storefront country, destination and payment method.
- **Amounts** — Item price and shipping with currency codes.
- **Change** — First screen where the two runs differ.
- **Expectation** — Market and currency the buyer should see for that destination.

If shipping changes in the same currency, investigate the rate and zone as a distinct issue. If currency and item prices both change, check the destination market before adjusting the theme selector. The two captures will help you explain which amount moved and what determined it.

If your store serves several countries and buyers reach payment in an unexpected currency, bring one comparison across two destinations. We can review the path from the country selector to payment. [Shopify Markets consulting](/en/services/shopify-markets/).

Sources reviewed in December 2026. Example and tests are hypothetical.
