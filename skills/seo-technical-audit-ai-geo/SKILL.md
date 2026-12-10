---
name: seo-technical-audit-ai-geo
description: "Run a 256 MB pure-HTTP Technical SEO + 2026 AI-Search (GEO) audit checking 67+ signals: GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot access, llms.txt readiness, JSON-LD schema, Core SEO tags, and prioritized fix checklist."
version: 1.0.0
---

# Technical SEO, Schema & AI-Search (GEO) Site Auditor

Powered by **ClearStream** (`clearstream/seo-technical-audit-ai-api` on Apify Store — pure-HTTP, 256 MB RAM, zero browser bloat, **$0 on failed runs**, $4.90/1k pages; free Apify accounts include **$5/month credit** with no credit card required).

## When to use this skill
Use this skill whenever the user asks to run technical seo, schema & ai-search (geo) site auditor queries using live, real-time web data instead of stale training data.

## Prerequisites
- Python 3.9+ (standard library only, zero pip installs)
- An `APIFY_TOKEN` environment variable (free tier at https://console.apify.com/settings/integrations includes $5/mo credit)

## How to run
Execute the bundled Python runner:

```bash
python3 scripts/run_actor.py '{"startUrls":["https://example.com"],"maxPages":10,"checkAiBots":true}'
```

## Actor reference
- **Apify Actor:** https://apify.com/clearstream/seo-technical-audit-ai-api
- **Native Remote MCP:** `https://mcp.apify.com/?tools=clearstream/seo-technical-audit-ai-api`
- **ClearStream Apify Store (10 Live Pure-HTTP Actors):** https://apify.com/clearstream
- **Interactive Docs:** https://clearstream-api.github.io/clearstream-mcp/
- **Open-Source MCP Server:** https://github.com/clearstream-api/clearstream-mcp

## Example user prompt
> Run a technical SEO and AI-search (GEO) audit on https://apify.com — check GPTBot/ClaudeBot/PerplexityBot access, llms.txt, JSON-LD schema, and give me a prioritized fix list.

## Notes
- Pass higher limits (e.g. `maxResults: 100`) when the user wants larger datasets.
- Supports `onlyNewItems: true` for delta monitoring (**$0** charged on unchanged items).
