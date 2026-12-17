# Day 16: 14 Million Indexable Filter URLs (Without Killing the 2-Facet Pages Driving 40% of Revenue)

- **Date:** Wed, Dec 16, 2026
- **Type:** Troubleshooting Puzzle
- **Focus:** Crawl Budget + Product SEO

## Scenario

A 50,000-product marketplace (WooCommerce/custom) accidentally exposed **14 million indexable faceted filter URLs** (`?filter_color=blue&filter_size=M&orderby=price&in_stock=1`). *(And on Shopify, default `/collections/*/products/*` internal links create parallel duplicate product URLs too.)*

Googlebot spends 85% of its crawl budget on endless sort/filter combinations while new products take weeks to get indexed.

**Constraint:** You can't simply `Disallow: /*?*` or `noindex` everything—your top 1- and 2-attribute filter combinations (like *"red running shoes"* or *"waterproof hiking boots"*) drive **40% of non-brand organic revenue**.

## The Challenge

How do you architect selective indexation?

Drop your diagnosis in the replies on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).

✅ **[Read the Official Breakdown →](./solution.md)**
