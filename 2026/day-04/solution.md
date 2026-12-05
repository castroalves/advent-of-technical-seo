# Day 4 Solution: GPTBot & ClaudeBot Spiked Origin CPU to 100% — And Crawl-delay Won't Save You

[← Back to Day 4 Challenge](./README.md)

## Root Cause & Fix

- **Why `Crawl-delay` fails:** `Crawl-delay` is a non-standard directive that `GPTBot` and `ClaudeBot` **do not honor** (Google ignores it too). Treating every AI User-Agent identically also lumps foundation-model training crawlers together with live search/retrieval bots.
- **The engineering fix:**
  1. **Split bot roles in `robots.txt` (and declare `Content-Signal`):** Separate model-training crawlers (`GPTBot`, `ClaudeBot`, `Google-Extended`) from live search/citation bots (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`). Disallow low-value combinatorial/filter paths, and pair with granular `Content-Signal` preferences (`search`, `ai-input`, `ai-train`).
  2. **Serve bots from CDN edge cache:** Never let crawler traffic hit origin compute/DB for SSR pages—cache canonical HTML at the edge and serve `stale-while-revalidate`.
  3. **Selective edge rate limiting (verified bots only):** Apply per-IP/ASN rate limits at the WAF/CDN returning `429 Too Many Requests` with `Retry-After` (after verifying official bot IP feeds / reverse DNS so spoofed User-Agents are dropped).
  4. **Support Conditional GET:** Return `304 Not Modified` on `If-Modified-Since` / `ETag` requests for unchanged pages.

## Verify in 30 Seconds

Check your `robots.txt` role separation and verify edge cache hit ratios specifically for AI User-Agents in CDN logs (confirming origin RPS drops while `200`/`304` coverage on canonical pages stays healthy):

```text
# robots.txt — separate training from live search retrieval + declare Content-Signal
User-agent: GPTBot
Disallow: /filters/

User-agent: OAI-SearchBot
Allow: /
```

## Production Takeaway

AI crawlers have bursty concurrency patterns that degrade Googlebot crawl health if they share uncached origin compute. Controlling them is an edge-caching and bot-classification problem, not a `Crawl-delay` wish.
