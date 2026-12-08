# Day 7: `?srsltid=` and `?utm_` Exploded Crawl Budget and Serverless Bills 400%

- **Date:** Mon, Dec 7, 2026
- **Type:** Troubleshooting Puzzle
- **Focus:** Crawl Budget & Frameworks (Next.js/Nuxt)

## Scenario

You migrated a large store to an SSR/ISR framework (e.g., Next.js or Nuxt). Organic traffic is healthy—but `Googlebot`, `Bingbot`, and `OAI-SearchBot` are crawling millions of valid product URLs appended with `?srsltid=`, `?utm_source=`, `?fbclid=`, and `?gclid=`.

GSC Crawl Stats show massive duplicate URL crawling, and your **Edge Requests & Serverless Function Invocations bill jumped 400%** from cache misses.

**Constraint:** You cannot block those bots, and marketing still needs client-side ad attribution (`utm_`, `gclid`, `fbclid`, `srsltid`) to work for real users.

## The Challenge

How do you stop both the crawl bloat and the bill shock?

Drop your diagnosis in the replies on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).

✅ **[Read the Official Breakdown →](./solution.md)**
