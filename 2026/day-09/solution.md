# Day 9 Solution: Hero Image Is 65 KB AVIF + Preloaded, Yet LCP Is Still 5 Seconds

[← Back to Day 9 Challenge](./README.md)

## Root Cause & Fix

- **Why image compression alone wasn't enough:** Compressing image bytes only optimizes **Resource Load Duration**—just 1 of the **4 official LCP sub-parts** exposed in Lighthouse and the PageSpeed Insights API (**TTFB**, **Load Delay**, **Load Duration**, **Render Delay**).
- **Top hidden culprits when image bytes are already tiny:**
  1. **High TTFB (>1.5s):** The browser cannot even see `<link rel="preload">` until the first HTML byte arrives from an uncached or slow SSR origin.
  2. **Accidental `loading="lazy"` on the LCP image:** Shared WordPress themes or `<Image />` components often default to `loading="lazy"`, forcing the browser to defer fetching until layout—fighting your own `preload`.
  3. **Render-blocking CSS/JS + missing `fetchpriority="high"`:** Heavy blocking stylesheets or synchronous scripts inflate **Render Delay** long after the image finishes downloading.
  4. **JS-dependent hero mounting:** A hero banner or slider waits for client-side hydration (or an API call) before inserting the `<img>` into the DOM.

## Verify in 30 Seconds

Query the **PageSpeed Insights API** (`https://www.googleapis.com/pagespeedonline/v5/runPagespeed`) and inspect `audits["lcp-breakdown-insight"]` / `lcp-lazy-loaded` + `prioritize-lcp-image` alongside `chromeuxreport` field metrics—and double-check the rendered `<img>` tag:

```html
<!-- Classic CMS/framework bug: preload + loading="lazy" on the hero image -->
<img src="/hero.avif" loading="lazy" alt="Hero" />
```

## Production Takeaway

Stop guessing with image compression when TTFB or Render Delay owns 80% of your LCP budget. Pull the 4 LCP sub-parts via the PSI API across template types to fix the actual phase that's slow.
