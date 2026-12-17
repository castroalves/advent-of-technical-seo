# Day 16 Solution: 14 Million Indexable Filter URLs (Without Killing the 2-Facet Pages Driving 40% of Revenue)

[← Back to Day 16 Challenge](./README.md)

## Root Cause & Fix

Adding `<meta name="robots" content="noindex">` **does not save crawl budget**—Googlebot still has to crawl the URL to see the tag. And blanket-blocking `?` kills high-intent long-tail landing pages.

**The engineering architecture:**

1. **Build a data-driven indexation allowlist:** Combine GSC query demand, internal site-search logs, and GA4 revenue to select high-demand 1- and 2-facet combinations with ≥N in-stock products. Promote those winners into **clean, static-looking canonical URLs** (`/running-shoes/waterproof`) with crawlable `<a href>` links and XML sitemaps.
2. **Eliminate crawl paths to low-value combinations:** Keep sort orders (`?orderby=`), price sliders, and 3+ facet combinations **non-crawlable** (render via `<button>` / client fetch state or fragment `#` instead of `<a href>`), or route them under a dedicated prefix blocked in `robots.txt` after verifying zero external backlinks or organic traffic.
3. **Fix platform duplicate paths:** Ensure WooCommerce attribute archives don't cross-index endlessly, and on Shopify ensure theme templates link directly to `/products/handle` (`product.url`) rather than `/collections/.../products/handle`.

## Verify in 30 Seconds

Compare raw server logs by URL pattern (`200` on allowlisted category facets vs. zero crawl waste on `?orderby=`/`?filter_`) and watch **GSC → Settings → Crawl stats** response distribution:

```text
Non-link UI / Blocked: ?orderby=*, ?min_price=*, 3+ facets (saves crawl budget)
Clean Canonical URL:   /running-shoes/waterproof (1-2 high-demand facets, self-canonical)
```

## Production Takeaway

Faceted navigation is where crawl budget, revenue, and frontend link architecture collide. Let 1st-party demand data decide which facets earn an `<a href>` and a canonical URL.
