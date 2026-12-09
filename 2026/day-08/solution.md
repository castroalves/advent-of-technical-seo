# Day 8 Solution: Your Docs Rank #3 on Google, Yet Claude Code & Antigravity Recommend Your Competitor

[← Back to Day 8 Challenge](./README.md)

## Root Cause & Fix

- **Root cause:** Unlike Googlebot's Chromium renderer, coding agents fetch web pages via lightweight HTTP/search tools under tight **context-window budgets**, zero JS execution, and no interactive clicking. Tabbed JS code examples disappear, 350 KB of sidebar/nav HTML burns token budget before reaching SDK examples, and interactive pricing calculators look like missing pricing.
- **The technical fix for AI & coding-agent discovery:**
  1. **Render complete docs & un-tabbed code examples in raw HTML:** Server-render quickstarts, auth headers, SDK snippets, and transparent pricing tables directly in initial HTML (no hidden JS tabs).
  2. **Support `Accept: text/markdown` ("Markdown for Agents"):** Use HTTP content negotiation at your CDN/edge to strip navigation/CSS chrome and serve clean Markdown—cutting token overhead by **70–80%** and keeping code blocks intact.
  3. **Auto-generate `/llms.txt` & `/llms-full.txt`:** Publish a structured index of canonical quickstarts, API guides, and changelog URLs generated straight from your docs build (zero drift).
  4. **Expose machine-readable specs & tool manifests:** Host public, unauthenticated **OpenAPI/JSON Schema** specs and **MCP server / tool manifests** so coding agents retrieve exact parameter schemas rather than guessing.

## Verify in 30 Seconds

Fetch your quickstart and pricing pages with `curl -sA "ChatGPT-User/1.0"` and `curl -sH "Accept: text/markdown"`, confirming an LLM can extract a working integration in under 4,000 tokens:

```bash
# Test what an AI coding agent sees when fetching your docs with Markdown negotiation:
curl -sH "Accept: text/markdown" https://docs.example.com/quickstart | head -n 25
```

## Production Takeaway

SEO in 2026 isn't just winning human clicks—for B2B, SaaS, and dev tools, **developer discovery happens inside agent loops**. Clean HTML + Markdown negotiation + machine-readable specs are the new technical SEO moat.
