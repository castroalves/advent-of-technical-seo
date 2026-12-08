# Day 7 Solution: `?srsltid=` and `?utm_` Exploded Crawl Budget and Serverless Bills 400%

[← Back to Day 7 Challenge](./README.md)

## Root Cause & Fix

- **Root cause:** Default CDN and framework cache keys treat every unique query-string permutation as a **distinct cache entry**. Bots discover tagged URLs from Google Merchant Center (`srsltid`), social links, or ad landing pages—wasting crawl capacity and triggering cold SSR/ISR renders for every single parameter string.
- **The engineering fix:**
  1. **Normalize CDN cache keys (best):** Configure your CDN/proxy (Cloudflare Cache Rules, CloudFront Cache Policy, Fastly VCL) to **exclude known tracking query parameters** (`srsltid`, `utm_*`, `fbclid`, `gclid`, `mc_cid`) from the cache key. Users keep the full URL in the browser bar for GA4/ad pixels, while bots and humans hit the exact same cached HTML.
  2. **Edge middleware rewrite (not redirect) for SSR:** If your platform doesn't expose cache-key query ignore, rewrite known tracking params out of the internal render key in Edge Middleware while preserving the browser URL—or allowlist only true functional query params (`page`).
  3. **Enforce self-referencing clean canonicals + `robots.txt`:** Ensure rendered `<link rel="canonical">` always points to the clean parameterless URL, and disallow pure tracking-param crawl waste only *after* verifying zero organic entry equity (`Disallow: /*?*utm_`).

## Verify in 30 Seconds

Hit `/shoes/running-pro?utm_test=123` twice and confirm `X-Cache` / `X-Vercel-Cache` returns `HIT` on the cached base path with zero new serverless invocations—and verify the `<link rel="canonical">` strips `?utm_test`:

```text
# Cache key normalization: strip tracking params before ISR/SSR lookup
/shoes/running-pro?srsltid=AfmBOoq...&utm_source=x  -->  cache key: /shoes/running-pro
```

## Production Takeaway

Unbounded tracking parameters are a dual tax on modern JS stacks—they fragment crawl equity *and* turn O(100k) cached SKUs into O(millions) of serverless executions.
