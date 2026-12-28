---
pair: variante-datos-desincronizados
title: "They select green and see blue… which variant are they buying?"
seoTitle: "Shopify Variant Image and Price Not Updating Together"
description: "Compare the selection, image, price and cart item to investigate a Shopify page that keeps details from the previous variant."
keyword: "Shopify Variant Image and Price Not Updating Together"
date: '2026-12-28'
tags: ['Shopify', 'Themes']
faq:
  - q: "Where do I start when the image stays the same?"
    a: "Check the image assigned to the variant, then reproduce the selection on the storefront. Record expected and observed results."
  - q: "Can each variant have several assigned images?"
    a: "Shopify documents one assigned image per variant. The product gallery can display additional images."
  - q: "Is a changed selector enough to confirm the fix?"
    a: "Check price, availability and the reference added to the cart too. Buyers need a consistent journey across those details."
cta:
  heading: "Review my variant selector"
  text: "Share the case, expected result and first screen where it differs."
  label: "Review my variant selector"
---

If selecting another variant leaves the previous image or price on screen, check that variant’s admin data and reproduce the selection through to the cart. Record what updated and what stayed behind. This gives you a concrete case for reviewing catalog assignment or theme behaviour.

The buyer selects green. The photo stays blue. The price looks like another size.

Now they have to guess what will arrive.

## Check one specific combination

Choose a reference with two easily distinguished options. Record its name, variant, expected price and assigned image. Shopify supports one assigned image per variant and additional images in the product gallery. Check that association before uploading the whole photo set again. [Variant images](https://help.shopify.com/en/manual/products/product-media/add-images-variants).

In a hypothetical example, a green backpack has its own photo and costs more than the blue one. Write down both expected outcomes. Having both photos in the gallery still leaves the association with each selection to check.

## Follow the whole sequence

Open the page from its collection, choose blue and then green. Observe selection, image, price and availability message. Add the choice to a test cart and check the reference and quantity.

Repeat starting with green. Then change options at an ordinary mobile shopping pace. If the problem depends on a sequence, record the steps. “It sometimes fails” needs to become “starting here, with these selections, it ends like this”.

These checks are proposed. They were not executed on a store for this article.

## Compare the theme under review

Record theme name and version, product template and apps involved in the page. Shopify’s troubleshooting process includes checking local issues and theme components. Use it to narrow down the case before changing code. [Theme troubleshooting](https://help.shopify.com/en/manual/online-store/themes/theme-support/troubleshooting).

For a preview comparison, keep the same product and sequence. The [preview versus published theme guide](/en/blog/shopify-theme-preview-live-difference/) explains the context worth recording. Preserve the initial data before changing assignments or settings.

## Define what must update together

For the fictional backpack, accepting a correction requires selection, image, amount and cart variant to agree. Include an unavailable combination if the catalog has one and record what buyers should see.

For heaven’s sake, do not close the issue just because the photo moves. Check which reference the purchase button adds afterwards.

For a stock message alone, follow the [sold-out product diagnosis](/en/blog/shopify-sold-out-with-stock/). When several parts remain out of step, give the complete journey to the theme maintainer.

To assess the review, send two variants and the sequence reproducing the difference. [Shopify theme development](/en/services/custom-shopify-themes/).

Sources reviewed in December 2026. Example and tests are hypothetical.
