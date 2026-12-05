# Day 5: GSC Says `robots.txt` Failed, Browser Shows 200 OK — 60-Second WAF & Bot Triage

- **Date:** Sat, Dec 5, 2026
- **Type:** Weekend Field Note
- **Focus:** WAF, `robots.txt` & Crawlers

## The Problem

Operating our own crawler (`NiaraAuditBot/1.0`) across hundreds of domains, we see this every single week: Google Search Console flags a `robots.txt` fetch error—or AI search referrals from `PerplexityBot` and `OAI-SearchBot` drop to zero—while the site loads `200 OK` in your browser.

Before blaming Google or rewriting application code, run this **60-second WAF & bot triage**.

## 5 Checks That Catch 95% of Silent Bot Blocks

1. **WAF / CDN "Block AI Bots" & Managed Challenges:** Cloudflare, AWS WAF, and Akamai frequently enable "Block AI Bots", AI Labyrinth honeypots, or JS/TLS challenges that drop `OAI-SearchBot`, `PerplexityBot`, audit crawlers, and even misclassified `Googlebot` requests at the edge—**before they ever reach origin logs**.
2. **Cloud ASN / Datacenter IP Filtering:** Blocking AWS/GCP/Azure IP ranges to fight scrapers silently kills legitimate audit bots and cloud-hosted AI retrieval crawlers.
3. **Edge Cache Poisoning:** A transient `502`/`503` or `403` for `robots.txt` got cached at the CDN under a bot-specific cache key.
4. **IPv6 vs. IPv4 Routing Mismatch:** Googlebot prefers IPv6 when an `AAAA` record exists; a broken IPv6 firewall or vhost fails silently while your laptop tests IPv4.
5. **Redirect Chains & Googlebot's 500 KiB Cap:** More than 5 redirect hops or a bloated `robots.txt` exceeding **500 KiB** truncates critical rules.

## 60-Second Terminal Triage

Test both IPv4 and IPv6 explicitly as `Googlebot`, plus an AI search User-Agent, and inspect **CDN/WAF Security Event logs** (not origin logs):

```bash
curl -4 -i -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" https://example.com/robots.txt
curl -6 -i -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" https://example.com/robots.txt
curl -i -A "OAI-SearchBot/1.0" https://example.com/
# Watch for HTTP 403 + cf-mitigated: challenge (blocked at edge before origin logs!)
```

Allowlist verified bot IP feeds / ASNs so legitimate search, AI retrieval, and audit crawlers bypass challenge rules while spoofers stay blocked.

## Production Takeaway

Origin logs only show requests that *survived* your edge security stack. Always verify `Googlebot`, AI search bots, and your audit crawler at the WAF layer first.

Join the discussion on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).
