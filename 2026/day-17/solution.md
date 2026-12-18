# Day 17 Solution: Out-of-Stock Products at Scale: `200`, Soft 404, `404`, `410`, or `301`?

[← Back to Day 17 Challenge](./README.md)

## Root Cause & Fix

The exact HTTP + UX + Schema matrix for out-of-stock and discontinued products across 3 inventory states:

1. **Temporarily Out of Stock (Restocking Soon):** Keep `200 OK` and **keep it indexed**. Update `Product > Offer.availability` schema to `OutOfStock`, keep full specs and reviews intact, and display a *"Notify me when back in stock"* capture + **in-stock alternative products above the fold** (protects both rankings and conversion).
2. **Permanently Discontinued WITH a Direct Successor (e.g., v2 Model):** Return **`301` directly to the exact replacement SKU** (or narrowest parent subcategory only if tightly relevant—**never mass-301 discontinued products to `/`, which Google treats as a Soft 404**).
3. **Permanently Discontinued WITH No Equivalent:** Return **`404 Not Found` or `410 Gone`** (serving a helpful custom 404 template with search + related in-stock items for humans). Do **not** leave a `200 OK` *"Item unavailable"* stub—it creates Soft 404s and wastes crawl budget.

## Verify in 30 Seconds

Check **GSC → Page Indexing → Soft 404**, validate `Offer.availability` in Rich Results Test, and cross-check URLs with external backlinks before returning `410`:

```json
// Temporarily out-of-stock: keep 200 OK + update Offer.availability
"offers": {
  "@type": "Offer",
  "availability": "https://schema.org/OutOfStock"
}
```

## Production Takeaway

Mass-301ing dead SKUs to the homepage is one of the fastest ways to earn thousands of Soft 404s. Tie HTTP status codes directly to catalog/PIM inventory states (`active`, `backorder`, `superseded_by`, `retired`).
