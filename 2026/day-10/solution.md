# Day 10 Solution: 200 OK and 380 KB Brotli — Yet Bottom Copy & JSON-LD Aren't Indexed

[← Back to Day 10 Challenge](./README.md)

## Root Cause & Fix

- **Root cause:** **Googlebot enforces a strict 2 MB (2,097,152 bytes) limit on HTML files—measured *uncompressed*, not over-the-wire Brotli or Gzip transfer size.**
- **Why `380 KB` Brotli still breaks:** Highly repetitive HTML (inline SVG icon sprites, embedded CSS, or massive Next.js `__NEXT_DATA__` / Nuxt `__NUXT_DATA__` hydration JSON payloads) compresses dramatically over the wire, easily expanding to **2.4+ MB uncompressed**.
- **What happens:** Googlebot **does not throw an error**—it silently stops parsing at 2 MB and drops everything past that byte offset (typically footer links, comparison tables, and bottom-placed JSON-LD). Massive raw HTML also hurts non-JS AI retrieval crawlers by flooding context windows with boilerplate noise.
- **The fix:**
  1. Externalize inline SVG sprites and CSS into separate cached assets.
  2. Prune unused database fields from SSR hydration props—serialize only what the component actually renders.
  3. Keep critical copy, internal links, and JSON-LD early in the document.

## Verify in 30 Seconds

Measure exact **decompressed** HTML bytes via `curl`, and inspect **GSC URL Inspection → View Tested Page → HTML** to see where Googlebot truncated:

```bash
# Check uncompressed HTML size (Googlebot truncates at 2 MB = 2,097,152 bytes)
curl -s --compressed https://example.com/flagship | wc -c
```

## Production Takeaway

Hydration JSON bloat is the modern version of nested-table HTML. Checking decompressed HTML byte budgets in CI/CD catches silent Googlebot truncation before launch.
