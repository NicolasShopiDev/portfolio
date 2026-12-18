---
pair: resenas-migracion-shopify
title: "You imported the reviews. Why is the product page still empty?"
seoTitle: "Shopify Reviews Missing After Migration?"
description: "Check import results, product mapping and the live product template before repeating a Shopify review migration."
keyword: "Shopify Reviews Missing After Migration"
date: '2026-12-18'
tags: ['Shopify', 'Migration']
faq:
  - q: "Does the product CSV move reviews?"
    a: "Check the separate export and import instructions for your review app."
  - q: "What should I check if the importer finished?"
    a: "Open one published review in the app, check its associated product and inspect that product’s template."
cta:
  heading: "Review my review migration"
  text: "Share the issue and the two pages or journeys you want to compare."
  label: "Review my review migration"
---

If the app confirms that reviews were imported and the product page is still empty, open one of those reviews in the admin. Check which product it belongs to and whether the live theme includes the block that displays it. Importing again leaves both questions unanswered.

## Check what you imported

Save the batch report and pick a review you can trace from its source file. Shopify’s product CSV loads catalog data. Reviews stored in an app have their own export and import path. For a transfer between two stores using Judge.me, the vendor documents a workflow available on its free plan and explains how to map references to destination products. [Shopify product imports](https://help.shopify.com/en/manual/products/import-export/import-products) · [Judge.me review transfers](https://judge.me/help/en/articles/13045740-migrating-reviews-between-two-shopify-stores).

## Follow one review to the right product

In a hypothetical example, a backpack keeps its name after the move but has a different product ID. Check which identifier your importer expects and what it points to in the new store. In Judge.me, manual mapping lets you connect a reference from the source file to a destination product. If a review landed as a store review, look for it in that category. [Judge.me import troubleshooting](https://judge.me/help/en/articles/8223415-fixing-errors-when-importing-reviews).

## Open the template the product actually uses

Once you confirm the association, check the review’s publication status and open the live page. If the catalog uses several templates, find the affected product’s template and confirm that it includes the review block. Check the star badge and written review widget separately. A screenshot of the default template helps little if the backpack uses another one.

For three products, record how many reviews you expected, how many were assigned and how many display as published. Include a product with a different template and check on mobile. Keep a record of what failed before rerunning a batch to avoid duplicates. Check verification status and external channels separately. Judge.me warns that reviews transferred between stores lose verification in the destination account. [Review transfer considerations](https://judge.me/help/en/articles/13045740-migrating-reviews-between-two-shopify-stores).

If you’re preparing a migration, bring the import report and two product pages, one that displays reviews and one that fails. [Shopify migration services](/en/services/shopify-migration/).

Sources reviewed in December 2026.
