# Day 3: 35% of Your GSC API Clicks Are Missing (And It's Not the 1,000-Row Limit)

- **Date:** Thu, Dec 3, 2026
- **Type:** Troubleshooting Puzzle
- **Focus:** 1st-Party Data (GSC API)

## Scenario

You're building an automated SEO anomaly detector using the **Google Search Console Search Analytics API** (`searchanalytics.query`).

You pull daily clicks grouped by `dimensions: ["date", "page", "query"]` for a site averaging **8,000 rows/day**—well below the API's **25,000-row-per-request limit**—with zero filters applied.

Yet when you sum the clicks across all rows, the total is **35% lower** than the total clicks shown in the GSC Web UI for the exact same dates.

## The Challenge

Where did the missing 35% go, and how do you architect your pipeline around it?

Drop your diagnosis in the replies on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).

✅ **[Read the Official Breakdown →](./solution.md)**
