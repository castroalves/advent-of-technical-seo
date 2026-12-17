# Day 15 Solution: 500,000 WooCommerce & Enterprise SKUs Stuck in "Crawled – Currently Not Indexed"

[← Back to Day 15 Challenge](./README.md)

## Root Cause & Fix

Google refuses to allocate index capacity to hundreds of thousands of low-differentiation, duplicate-text URLs. Fixing this is a **data-modeling and taxonomy problem**, not a bulk prompt-spinning exercise:

1. **Consolidate zero-demand SKU variants:** Merge size/color permutations with no distinct search demand onto canonical parent pages (`ProductGroup` + `hasVariant` structured data), cutting index bloat immediately.
2. **Enrich templates from 1st-party structured attributes:** Programmatically render unique value modules—normalized technical specs, compatibility matrices (e.g., *"Fits 2021–2026 Model Y"*), real-time inventory/delivery SLAs, and verified customer Q&A/review summaries governed by strict **Brand Guidelines** (no hallucinated claims).
3. **Prune dead inventory using 1st-party data:** Use 12-month GSC + GA4 + backlink signals to `noindex` or `410` permanently dead zero-impression SKUs so crawl and quality signals concentrate on active catalog pages.

## Verify in 30 Seconds

Track `Indexed / Submitted` ratios by category in GSC Sitemaps and monitor non-brand long-tail SKU impressions post-consolidation:

```text
Before: /shirt-red-s, /shirt-red-m, /shirt-blue-s (350k thin near-dupes)
After:  /shirt (1 canonical parent w/ ProductGroup schema + 1st-party data modules)
```

## Production Takeaway

This is exactly why Niara's Bulk Content pairs spreadsheet/API scale with strict Brand Guidelines and structured product attributes: at 500k+ SKUs, clean data modeling beats generic AI fluff every single time.
