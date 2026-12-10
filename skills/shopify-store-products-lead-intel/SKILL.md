---
name: shopify-store-products-lead-intel
description: "Scrape any Shopify store without a browser: full product catalog, live best-seller rankings, theme & 45+ installed apps/pixels, homepage contact emails, social profiles, price drops, and A+..D lead score."
version: 1.0.0
---

# Shopify Store Products, Best-Sellers & Lead Intel

Powered by **ClearStream** (`clearstream/shopify-store-products-intel-api` on Apify Store — pure-HTTP, 256 MB RAM, zero browser bloat, **$0 on failed runs**, $0.79/1k products; free Apify accounts include **$5/month credit** with no credit card required).

## When to use this skill
Use this skill whenever the user asks to run shopify store products, best-sellers & lead intel queries using live, real-time web data instead of stale training data.

## Prerequisites
- Python 3.9+ (standard library only, zero pip installs)
- An `APIFY_TOKEN` environment variable (free tier at https://console.apify.com/settings/integrations includes $5/mo credit)

## How to run
Execute the bundled Python runner:

```bash
python3 scripts/run_actor.py '{"storeUrls":["https://allbirds.com"],"maxProductsPerStore":10,"includeBestSellers":true,"includeStoreIntel":true}'
```

## Actor reference
- **Apify Actor:** https://apify.com/clearstream/shopify-store-products-intel-api
- **Native Remote MCP:** `https://mcp.apify.com/?tools=clearstream/shopify-store-products-intel-api`
- **ClearStream Apify Store (10 Live Pure-HTTP Actors):** https://apify.com/clearstream
- **Interactive Docs:** https://clearstream-api.github.io/clearstream-mcp/
- **Open-Source MCP Server:** https://github.com/clearstream-api/clearstream-mcp

## Example user prompt
> Analyze allbirds.com on Shopify: list their top 10 best-selling products, installed apps/pixels, contact emails, and B2B lead score.

## Notes
- Pass higher limits (e.g. `maxResults: 100`) when the user wants larger datasets.
- Supports `onlyNewItems: true` for delta monitoring (**$0** charged on unchanged items).
