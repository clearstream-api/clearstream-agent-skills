---
name: google-ads-youtube-competitor-spy
description: "Spy on active Google Search, Display, and YouTube ads from the official Google Ads Transparency Center over pure RPC (zero proxy, <2s): isolate 30d+/90d+ winning creatives, ad formats, regions, and landing pages."
version: 1.0.0
---

# Google Ads & YouTube Competitor Ad Spy

Powered by **ClearStream** (`clearstream/google-ads-transparency-api` on Apify Store — pure-HTTP, 256 MB RAM, zero browser bloat, **$0 on failed runs**, $2.25/1k ads; free Apify accounts include **$5/month credit** with no credit card required).

## When to use this skill
Use this skill whenever the user asks to run google ads & youtube competitor ad spy queries using live, real-time web data instead of stale training data.

## Prerequisites
- Python 3.9+ (standard library only, zero pip installs)
- An `APIFY_TOKEN` environment variable (free tier at https://console.apify.com/settings/integrations includes $5/mo credit)

## How to run
Execute the bundled Python runner:

```bash
python3 scripts/run_actor.py '{"domains":["notion.so"],"region":"US","maxAds":15}'
```

## Actor reference
- **Apify Actor:** https://apify.com/clearstream/google-ads-transparency-api
- **Native Remote MCP:** `https://mcp.apify.com/?tools=clearstream/google-ads-transparency-api`
- **ClearStream Apify Store (10 Live Pure-HTTP Actors):** https://apify.com/clearstream
- **Interactive Docs:** https://clearstream-api.github.io/clearstream-mcp/
- **Open-Source MCP Server:** https://github.com/clearstream-api/clearstream-mcp

## Example user prompt
> Find all active Google Search and YouTube ads for notion.so in the US and highlight the longest-running 30d+ winning campaigns.

## Notes
- Pass higher limits (e.g. `maxResults: 100`) when the user wants larger datasets.
- Supports `onlyNewItems: true` for delta monitoring (**$0** charged on unchanged items).
