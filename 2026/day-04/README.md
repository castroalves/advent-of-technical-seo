# Day 4: GPTBot & ClaudeBot Spiked Origin CPU to 100% — And Crawl-delay Won't Save You

- **Date:** Fri, Dec 4, 2026
- **Type:** Troubleshooting Puzzle
- **Focus:** AI SEO & Crawling Controls

## Scenario

Origin CPU suddenly spikes to **100%**, starving Googlebot and inflating TTFB across the site. Server logs show `GPTBot`, `OAI-SearchBot`, and `ClaudeBot` hammering uncached filter and product URLs simultaneously.

You **want** visibility in ChatGPT Search and Claude answers without melting your origin.

**Constraint:** Adding `Crawl-delay: 10` to `robots.txt` won't save you.

## The Challenge

Why won't `Crawl-delay` work here, and what do you implement instead?

Drop your diagnosis in the replies on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).

✅ **[Read the Official Breakdown →](./solution.md)**
