# Day 14 Solution: We Decoupled WordPress Into a Static Site. LCP Hit 0.8s — Traffic Dropped 40%. Why?

[← Back to Day 14 Challenge](./README.md)

## Root Cause & Fix

The 4 classic decoupled / headless WordPress SEO traps:

1. **The WordPress backend (`cms.example.com`) got indexed:** Leaving the headless WP origin publicly reachable without `X-Robots-Tag: noindex` (or IP/auth gating) lets Googlebot crawl and index the raw WordPress theme alongside your static site—splitting authority or even outranking the frontend.
2. **Frontend pulled `post.content` without SEO metadata:** Standard `/wp-json/wp/v2/posts` only returns raw post fields—silently dropping Yoast/RankMath `<title>`, meta descriptions, custom `noindex` flags, canonicals, and JSON-LD unless explicitly exposed (via SEO REST/GraphQL extensions) and mapped into the static build.
3. **XML sitemaps still point to `cms.example.com`:** WordPress and SEO plugins auto-generate `/sitemap_index.xml` using the backend `home_url`—handing Google thousands of backend URLs instead of `www.example.com`.
4. **Internal body links & media reverted to backend hostnames:** WYSIWYG internal links inside `post.content` still point to `https://cms.example.com/post-slug/` unless rewritten during static build time.

## Verify in 30 Seconds

Run `site:cms.example.com` in Google, inspect `/sitemap_index.xml` URLs, and check rendered `<link rel="canonical">` + internal `<a href>` hostnames on `www.example.com`:

```bash
# Check if your headless WP backend is leaking into Google's index or XML sitemaps:
curl -s https://cms.example.com/sitemap_index.xml | head -n 15
curl -sI https://cms.example.com/ | grep -i "x-robots-tag"
```

## Production Takeaway

I've used WordPress since v1.2—including speaking at WordCamp BH 2014 on using WP as a REST API for a bike-sharing system back when almost nobody decoupled WP. Static frontends generated from WP are a superpower for *both* Google CWV and non-JS AI bots today—*if* you lock down the backend origin and serialize full SEO metadata into your build.
