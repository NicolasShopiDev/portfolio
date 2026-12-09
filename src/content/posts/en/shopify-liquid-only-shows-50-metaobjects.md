---
pair: liquid-solo-muestra-50-metaobjects-shopify
title: 'Shopify Liquid only shows 50 items from your metaobject list: why and how to fix it'
seoTitle: 'Shopify Liquid Only Shows 50 Metaobjects: The Fix'
description: 'Your metafield list has 120 entries and the for loop prints 50. It is a Liquid limit, not a bug. How to use paginate, and what to do when it does not work.'
keyword: shopify liquid only shows 50 metaobjects
date: '2026-12-09'
draft: true
tags: ['Liquid', 'Metaobjects', 'Metafields', 'Themes']
faq:
  - q: 'Why does my for loop only go through 50 items of a metaobject list?'
    a: 'Because Liquid returns at most 50 entries when you loop over a reference list or a metaobject definition without the paginate tag. The list stores every item; the loop only sees the first 50.'
  - q: 'How many metaobjects can a list metafield reference?'
    a: 'Up to 1,024 for metaobject reference lists, against 128 items for the other list types, according to Shopify''s metafield limits documentation checked on 9 December 2026.'
  - q: 'How do I loop over more than 50 entries in Liquid?'
    a: 'Wrap the loop in paginate with a page size of up to 250. If the list can exceed 250, add page navigation or narrow the list before rendering it.'
  - q: 'What if paginate still returns 50?'
    a: 'A public test from October 2026 reported that paginate did not work on a list in an app namespace ($app) while it did in the custom namespace. If that happens with an app, split the references across several metafields of 50 or fewer, or query the data with JavaScript.'
cta:
  heading: 'Does your catalog data fit in Liquid, or does it need a different architecture?'
  text: 'Tell me which list you are rendering, how many items it holds and where it is filled from. We can see whether paginating, splitting the data or moving it out of the theme makes sense.'
  label: 'Tell me what data you render'
---

Your metaobject list has 120 entries and the Liquid `for` loop prints 50 because 50 is the most Liquid returns from a loop without the `paginate` tag. Nothing is broken and no data is lost: it is stored, the loop just cannot see it.

The official way out is to wrap the loop in `paginate` and ask for up to 250 per page. And here is the part almost nobody mentions... there is one case where that does not work.

Let's go in order.

## Where does the 50 limit come from?

From Liquid, not from your list. Shopify separates what you can store from what a page can load when it renders.

Storage is generous. A list metafield of metaobject references holds up to 1,024 items, and the other list types 128. A metaobject definition can have a million entries. See the [metafield limits](https://shopify.dev/docs/apps/build/metafields/metafield-limits) and the [metaobject limits](https://shopify.dev/docs/apps/build/metaobjects/metaobject-limits) pages.

Rendering is different. When a theme loops over `metaobject_definition.values` or a `list.metaobject_reference` or `list.mixed_reference` metafield without `paginate`, Liquid returns 50 entries. For product, file and other reference lists, the metafield documentation states the same cap of 50.

That is why the symptom is so confusing. In the admin you see all 120 swatches, colors, locations or testimonials. On the storefront you get 50 and no error at all.

## How do I check it is this limit and not something else?

With a two-line test. Print the list size and count the loop iterations:

```liquid
{%- assign list = product.metafields.custom.swatches.value -%}
{%- assign turns = 0 -%}
{%- for item in list -%}
  {%- assign turns = turns | plus: 1 -%}
{%- endfor -%}
<!-- size: {{ list.size }} · iterations: {{ turns }} -->
```

`custom.swatches` is a made-up name: replace it with yours. According to the documentation, `size` returns the total number of referenced entries even when a loop without `paginate` only goes through the first 50.

If you see `size: 120 · iterations: 50`, it is this limit. If the size is already 50, the problem is upstream, in how the list is filled. If the list comes out empty, first check that the definition has storefront access enabled and that the entries are published, not drafts.

## How do I loop over more than 50 entries?

With `paginate`. It is the method Shopify documents, and it works on lists, not only on collections:

```liquid
{% paginate product.metafields.custom.swatches.value by 250 %}
  {% for swatch in product.metafields.custom.swatches.value %}
    {{ swatch.name.value }}
  {% endfor %}
{% endpaginate %}
```

Each page returns up to 250 entries. If your list can go past 250, you need one of two things: page navigation (the `paginate` object or the `default_pagination` filter) or a smaller list before rendering. In other words, asking yourself whether you really want 400 items on a single product page.

I keep coming back to that question because it is usually the right one. A product page with 300 color swatches on screen is rarely a good product page. Before fighting the limit, think about whether shoppers need to see everything at once or are better served by a filter, a search box or a selection of the most common ones.

## What if paginate still returns 50?

It can happen, and there is a public report about it. On 10 October 2026 a developer posted a [test on a development store](https://community.shopify.dev/t/paginate-on-a-list-metaobject-reference-metafield-works-for-the-custom-namespace-but-returns-only-the-first-50-for-app/38496) in Shopify's developer forum. It compared two list metafields holding the same 120 metaobjects:

- With a metafield in the `custom` namespace, `paginate by 250` looped over all 120.
- With a metafield in the `$app` namespace (the one an app creates through its configuration), the loop stayed at 50 and, with `paginate by 50`, repeated the same 50 entries on every page.

A Shopify team member replied on 15 October that they had noted the behavior and the feedback on the documentation, and would follow up if there was an update. I could not reproduce it on a store of my own and I do not know whether it is still the same today: treat it as a reported case, not a closed fact.

The practical consequence is simple. If the list is yours (the `custom` namespace or one owned by the store), try `paginate` first. If it belongs to an app, do not assume it works: measure it with the counter above.

## Plan B: split the list or take it out of Liquid

When `paginate` is not enough, there are two reasonable exits.

**Split the data.** This is what a Shopify team member proposed in a [May 2026 thread](https://community.shopify.dev/t/liquid-how-can-i-access-more-than-50-metaobjects-referenced-to-a-product-metafield/34188): spread the references across several metafields of 50 or fewer and loop over each one. It works and depends on nothing unusual. It costs one extra definition per block and the person editing has to know which block each item goes in, so it only pays off if the number of blocks is small.

**Fetch them with JavaScript.** Query the metafield from the Storefront API in the browser. It removes the Liquid cap, but adds a request, a loading state and a gap in the initial HTML that search engines do not see. It is not my first choice for content you want indexed.

## A performance detail that matters more than the limit

Rendering many metaobjects is not free. Shopify's [performance guide](https://shopify.dev/docs/storefronts/themes/best-practices/performance/move-metafield-access-outside-loops) warns that loops over metaobject entries are particularly expensive, because each entry queries the backend, and that `paginate` lets you walk further but multiplies the backend work instead of removing it. Its advice is to use these loops only when the page needs them and to cap them with `limit` when a sample is enough.

Put differently: a limit of 50 is not just an annoyance, it also protects you from a slow page. If you raise it to 250, compare load times before and after. I cover the method in [which apps slow down your Shopify store and how to measure them](/en/blog/apps-slowing-shopify/).

And there is a second limit that bites once you finally render everything: Liquid loads only 1,000 unique entries of a single metaobject type per page, and going over it renders a Liquid error instead of the entries. The documentation lists it in its limits table.

## Summary for deciding

- **Your loop prints 50 and the list has more:** it is the Liquid limit. Confirm it by comparing `size` with the iterations.
- **Your own list, up to 250 items:** `paginate by 250` around the loop.
- **More than 250:** page navigation, or shrink the list before rendering.
- **An app's list that stays at 50:** split it across several metafields or query it with JavaScript.
- **Always:** measure load time and ask whether shoppers need to see everything at once.

The limit values were checked on 9 December 2026 in Shopify's official documentation. If the table changes, the documentation wins, not this article. Everything above comes from that documentation and the threads cited; the code snippets are illustrative and I did not run them on a store for this article.

If you want to see how I work with themes and custom data, you can read [about me](/en/about/) or browse the [published projects](/en/projects/).
