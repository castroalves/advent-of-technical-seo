# Day 14: We Decoupled WordPress Into a Static Site. LCP Hit 0.8s — Traffic Dropped 40%. Why?

- **Date:** Mon, Dec 14, 2026
- **Type:** Troubleshooting Puzzle
- **Focus:** Headless WordPress & Static SEO

## Scenario

You decoupled WordPress as a headless CMS (REST API / WPGraphQL) feeding a static frontend (`www.example.com`).

LCP dropped to **0.8s**, Lighthouse hit **99**, and every redirect looks clean. Yet three weeks post-launch, organic traffic dropped **40%** and GSC shows weird duplicate/staging URLs appearing.

**Constraint:** The static frontend itself returns `200 OK` with zero `noindex` tags.

## The Challenge

What **4 decoupled WordPress SEO traps** silently broke your launch?

Drop your diagnosis in the replies on [LinkedIn](https://linkedin.com/in/cadudecastroalves) or [X (@ocadualves)](https://x.com/ocadualves).

✅ **[Read the Official Breakdown →](./solution.md)**
