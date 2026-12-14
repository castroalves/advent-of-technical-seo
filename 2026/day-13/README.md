# Day 13: The 2026 Agent-Ready Web Stack (`Accept: text/markdown`, `llms.txt`, `Content-Signal`, WebMCP)

- **Date:** Sun, Dec 13, 2026
- **Type:** Weekend Cheat Sheet
- **Focus:** AI Agent Web Standards

## The Reality Check

Half of LinkedIn says *"Add `/llms.txt` and you'll 10x AI traffic!"* The other half says *"Ignore all of it."*

Both extremes miss the architecture nuance. Here is the **evidence-based 2026 CTO blueprint** separating **Google Search** from the **Agentic Web**.

## The 5 Layers & Where Each Actually Matters

1. **Google Search & AI Overviews → Clean SSR HTML + JSON-LD:** Google does **not** use `/llms.txt` or Markdown endpoints for core Search rankings. Semantic HTML, clean headings, tables, and valid structured data still rule.
2. **`Accept: text/markdown` ("Markdown for Agents") → Token Efficiency for Crawlers & Coding Agents:** Edge content negotiation (e.g., Cloudflare Markdown for Agents or Edge Workers) returns clean Markdown when agents send `Accept: text/markdown`, stripping nav/footer/JS bloat and cutting token usage **70–80%**.
3. **`/llms.txt` & `/llms-full.txt` → High ROI for Dev Docs, SaaS & APIs:** Low consumer search impact today, *high* practical utility for developer tools and coding agents (Antigravity, Claude Code, Codex)—provided it is **auto-generated in CI/CD** from your docs source of truth (zero drift).
4. **`Content-Signal` (`search`, `ai-input`, `ai-train`) → Granular Permissions:** Moves beyond blunt `robots.txt` blocks to declare separate policies for search indexing, real-time agent retrieval, and foundation model training.
5. **WebMCP (`navigator.modelContext.registerTool()`) → The Next Frontier (Actions, Not Just Reading):** Emerging browser standard allowing sites to expose structured JSON tool schemas so browser agents search catalogs or submit parameters directly without fragile DOM scraping.

## Check Real Agent Demand in Logs First

```bash
# Check real server logs first: are agents requesting /llms.txt or Accept: text/markdown?
grep -E "llms\.txt|OAI-SearchBot|ChatGPT-User|PerplexityBot|Claude-User" access.log | head -n 20
```

## Production Takeaway

Fix SSR HTML and structured data first. Then layer `Accept: text/markdown`, auto-generated `/llms.txt`, and `Content-Signal` where logs show real AI and coding-agent demand.

Join the discussion on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).
