# Day 2 Solution: GSC Live Test Is Green, Yet the Page Still Isn't Indexed After 6 Weeks

[← Back to Day 2 Challenge](./README.md)

## Root Cause & Fix

- **Why Live Test passes while the page stays unindexed:** **"Test Live URL"** only checks whether Googlebot *can* fetch and render a single URL on demand right now. It **completely bypasses** Google's indexing pipeline—which weighs crawl budget allocation, internal link equity, canonical clustering, and site-wide quality/duplication thresholds.
- **What to inspect next (in GSC URL Inspection → *Google Index* tab, NOT *Live Test*):**
  1. **Discovery → `Referring page` & `Sitemaps`:** If `Referring page` is empty or only shows a deep XML sitemap, the page is effectively orphaned or buried too deep in internal linking.
  2. **Indexing → `User-declared canonical` vs. `Google-selected canonical`:** Google may have folded your URL into another canonical cluster due to near-duplicate product/template copy.
  3. **Crawl Stats (`Settings → Crawl stats`) & `Last crawl`:** Slow TTFB or millions of low-value URLs (filter combinations, tag archives) starve crawl priority before Google commits index storage.

## Verify in 30 Seconds

Compare the **Google Index** tab vs. **Live Test** tab in GSC URL Inspection (or check `indexStatusResult` via the GSC URL Inspection API) alongside internal inlink depth in your site crawler:

```text
Live Test: "URL is available to Google" (on-demand fetch check)
Google Index tab: "Crawled - currently not indexed"
  -> Referring page: None detected
  -> Google-selected canonical: https://example.com/similar-product
```

## Production Takeaway

Auditing customer sites inside Niara's Site Audit, "Green in Live Test" is the #1 false comfort we see. Technical fetchability gets you past the front door; internal link authority, crawl efficiency, and content differentiation earn the index slot.
