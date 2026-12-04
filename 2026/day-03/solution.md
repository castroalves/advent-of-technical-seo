# Day 3 Solution: 35% of Your GSC API Clicks Are Missing (And It's Not the 1,000-Row Limit)

[← Back to Day 3 Challenge](./README.md)

## Root Cause & Fix

- **Root cause — anonymized queries, not pagination:** It is **not** a pagination bug or the 1,000-row Web UI display cap (the GSC Search Analytics API returns up to **25,000 rows per request**). For user privacy, Google omits rare/low-frequency long-tail queries whenever `query` is included in `dimensions`. Those clicks still count toward site and page totals, but rows tied to anonymized queries are dropped when you group by `query`.
- **How to architect around it:**
  1. **Separate totals from keyword granularity:** Run one API pull with `dimensions: ["date"]` (or `["date", "page"]` without `query`) for true traffic totals and anomaly alerts, and a separate `["date", "page", "query"]` pull for keyword-level analysis.
  2. **Use GSC Bulk Data Export to BigQuery:** The BigQuery export retains anonymized-query clicks in aggregate and flags them explicitly with `is_anonymized_query = TRUE`, letting you measure your exact long-tail blind spot.

## Verify in 30 Seconds

Query the GSC API with `dimensions: ["date"]` (without `query`) and compare the summed clicks against your `["date", "page", "query"]` pull—or inspect the exact anonymized-query share in BigQuery:

```sql
-- In GSC BigQuery Bulk Export:
SELECT
  is_anonymized_query,
  SUM(clicks) AS clicks
FROM `searchconsole.searchdata_site_impression`
GROUP BY 1;
```

## Production Takeaway

Building Search Analytics at Niara (pulling up to 5,000–25,000 GSC API rows instead of the UI's 1,000-row ceiling) taught us fast: alerting on summed `page + query` rows creates phantom drops whenever long-tail conversational volume shifts.
