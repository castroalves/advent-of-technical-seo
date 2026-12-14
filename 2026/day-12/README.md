# Day 12: Lighthouse 98 vs. CrUX Failing — Why We Built Both PSI and CrUX Into Our Site Audit

- **Date:** Sat, Dec 12, 2026
- **Type:** Weekend Field Note
- **Focus:** 1st-Party Data (PSI & CrUX)

## The Disconnect

Every week, an engineering team celebrates a **98 Lighthouse score** in CI—while Google Search Console flags **Poor Core Web Vitals** across mobile URLs.

That exact disconnect is why inside **Niara's Site Audit**, we pull **both PageSpeed Insights AND CrUX** instead of trusting lab scores alone.

## 5 Reasons Lab (Lighthouse) ≠ Field (CrUX / GSC CWV)

1. **p75 Real Devices & Networks:** CrUX reflects the **75th percentile** of real Chrome users—including mid-tier Android phones on congested 4G, not a clean CI runner.
2. **INP Requires Real Human Interactions:** Cold Lighthouse loads only measure TBT; CrUX INP captures real taps, filter clicks, and menu interactions across the full visit.
3. **Cookie Banners, Logged-In States & Tag Managers:** Real visitors hit CMP overlays, ad pixels, and A/B scripts that lab runs miss or skip.
4. **BFcache & Warm-Cache Distortion:** Real return navigations hit `bfcache`, whereas cold Lighthouse loads start from scratch.
5. **28-Day Rolling Window:** Even after shipping a real fix, GSC/CrUX takes up to **28 days** to roll out legacy slow sessions—use the **CrUX History API** (`queryHistoryRecord`) weekly to spot the inflection curve early.

## Verify Ground Truth with 1st-Party APIs

```bash
# 1) Query 28-day real-user p75 field metrics from CrUX API
curl -s "https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=$API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/","formFactor":"PHONE"}'

# 2) Query PSI API for both CrUX loadingExperience + Lighthouse lab diagnostics
curl -s "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://example.com/&strategy=mobile&key=$API_KEY"
```

## Production Takeaway

Use the **CrUX API** as your 1st-party source of truth for SEO CWV status, and the **PSI API** to pinpoint the exact scripts, LCP sub-parts, and CLS shifts causing it.

Join the discussion on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).
