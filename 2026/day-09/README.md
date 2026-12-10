# Day 9: Hero Image Is 65 KB AVIF + Preloaded, Yet LCP Is Still 5 Seconds

- **Date:** Wed, Dec 9, 2026
- **Type:** Troubleshooting Puzzle
- **Focus:** CWV & PageSpeed Insights API

## Scenario

Your **PageSpeed Insights API** audit flags Largest Contentful Paint (LCP) stuck at **5.0 seconds**.

The LCP element is an above-the-fold hero image. Engineering already:
- Converted it to AVIF/WebP (<65 KB)
- Properly sized it with `srcset`
- Served it from a fast CDN
- Added `<link rel="preload" as="image" href="...">` in `<head>`

Yet LCP barely moved.

## The Challenge

Which **4 LCP sub-parts** do you inspect in the PSI API payload to find the real bottleneck, and what are the most common culprits when image bytes are already tiny?

Drop your diagnosis in the replies on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).

✅ **[Read the Official Breakdown →](./solution.md)**
