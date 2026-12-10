# ClearStream Agent Skills

Six production-ready **Agent Skills** (`SKILL.md` + zero-dependency Python 3.9+ stdlib runners) for **Claude Code, Cursor, Codex, Gemini CLI, and OpenClaw** — backed by **10 live public pure-HTTP (`256 MB` RAM) Apify Store Actors** from [`@clearstream`](https://apify.com/clearstream) and the Official MCP Registry server [`io.github.clearstream-api/clearstream-mcp`](https://github.com/clearstream-api/clearstream-mcp) (`v1.1.0`).

- **Zero headless browsers, zero login cookies, zero pip installs** — pure HTTP endpoints billed at `$0` on failed or empty items.
- **Free tier included** — free Apify accounts include `$5/month` usage credit (no credit card required, ~2,000 YouTube transcripts or ~4,000 LinkedIn jobs/month).
- **Two execution paths per skill** — run the bundled stdlib Python CLI (`APIFY_TOKEN` via `Authorization: Bearer` header) or connect directly via zero-install **Streamable-HTTP MCP**.

## Quick Install

### Agent Skills CLI (Claude Code, Cursor, Codex, Gemini CLI)

```bash
npx skills add clearstream-api/clearstream-agent-skills
```

Or install a single skill directly:

```bash
npx skills add clearstream-api/clearstream-agent-skills --skill youtube-transcript-chapters-rag
npx skills add clearstream-api/clearstream-agent-skills --skill sec-edgar-filings-xbrl-form4
```

### Zero-Install Remote MCP (Streamable HTTP + OAuth)

Connect all 10 live public `@clearstream` Apify Actors without installing any local files:

```text
https://mcp.apify.com/?tools=clearstream/youtube-transcript-chapters-mcp,clearstream/linkedin-jobs-realtime-api,clearstream/google-ads-transparency-api,clearstream/linkedin-company-scraper-api,clearstream/youtube-channel-search-api,clearstream/sitemap-llms-markdown-crawler-api,clearstream/shopify-store-products-intel-api,clearstream/sec-edgar-filings-rag-api,clearstream/ats-tech-jobs-boards-api,clearstream/seo-technical-audit-ai-api
```

## Included Skills (6)

| Skill | What It Does | Apify Actor(s) | Live Rate (`/ 1k`) |
| --- | --- | --- | ---: |
| [`youtube-transcript-chapters-rag`](skills/youtube-transcript-chapters-rag/SKILL.md) | Cloud-IP safe YouTube transcripts from videos, playlists, channels, or search with chapters, `?t=` jump links, SRT/VTT, sponsor detection, and RAG chunks | [`clearstream/youtube-transcript-chapters-mcp`](https://apify.com/clearstream/youtube-transcript-chapters-mcp) | `$2.49` |
| [`linkedin-jobs-enrichment`](skills/linkedin-jobs-enrichment/SKILL.md) | Cookie-free LinkedIn + 6-in-1 ATS (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Remotive) jobs enriched with hiring-company website emails, 40+ tech stacks, USD salaries, and A+..D lead grades | [`clearstream/linkedin-jobs-realtime-api`](https://apify.com/clearstream/linkedin-jobs-realtime-api), [`clearstream/linkedin-company-scraper-api`](https://apify.com/clearstream/linkedin-company-scraper-api), [`clearstream/ats-tech-jobs-boards-api`](https://apify.com/clearstream/ats-tech-jobs-boards-api) | `$1.20–$3.50` |
| [`google-ads-youtube-competitor-spy`](skills/google-ads-youtube-competitor-spy/SKILL.md) | Spy on active Google Search, Display, and YouTube ads from the official Google Ads Transparency Center over pure RPC to isolate 30d+/90d+ winning creatives and landing pages | [`clearstream/google-ads-transparency-api`](https://apify.com/clearstream/google-ads-transparency-api) | `$2.25` |
| [`shopify-store-products-lead-intel`](skills/shopify-store-products-lead-intel/SKILL.md) | Extract full Shopify product catalogs, best-seller rankings, themes, 45+ installed apps/pixels, homepage contact emails, price drops, and A+..D B2B lead scores | [`clearstream/shopify-store-products-intel-api`](https://apify.com/clearstream/shopify-store-products-intel-api) | `$0.79` |
| [`seo-technical-audit-ai-geo`](skills/seo-technical-audit-ai-geo/SKILL.md) | Technical SEO + 2026 AI-Search (GEO) audit checking 67+ signals: GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot access, `llms.txt` readiness, JSON-LD schema, and prioritized fix checklist | [`clearstream/seo-technical-audit-ai-api`](https://apify.com/clearstream/seo-technical-audit-ai-api) | `$4.90` |
| [`sec-edgar-filings-xbrl-form4`](skills/sec-edgar-filings-xbrl-form4/SKILL.md) | Pull live SEC EDGAR 10-K, 10-Q, and 8-K filings, parsed Form 4 XML insider buys/sells, XBRL financial ratios (revenue, margins, FCF, debt), automated red flags, and RAG Markdown chunks | [`clearstream/sec-edgar-filings-rag-api`](https://apify.com/clearstream/sec-edgar-filings-rag-api) | `$2.25` |

## Usage Examples

Set your free Apify API credential once (`$5/mo` free usage at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)):

```bash
export APIFY_TOKEN="apify_api_..."
```

Run any skill directly from the terminal or let your coding agent invoke it from `SKILL.md`:

```bash
# 1. YouTube Transcript, Chapters & RAG Chunks
python3 skills/youtube-transcript-chapters-rag/scripts/run_actor.py \
  '{"urls":["https://www.youtube.com/watch?v=jNQXAC9IVRw"],"includeChapters":true,"includeRagChunks":true,"maxResults":5}'

# 2. LinkedIn Jobs + Hiring-Company Email & Tech Stack Enrichment
python3 skills/linkedin-jobs-enrichment/scripts/enrich_jobs.py \
  --keywords "AI Engineer" --location "United States" --published-at r604800 --max-jobs 15 --csv leads.csv

# 3. Google Ads & YouTube Competitor Spy
python3 skills/google-ads-youtube-competitor-spy/scripts/run_actor.py \
  '{"domains":["notion.so"],"region":"US","maxAds":15}'

# 4. Shopify Store Products & Lead Intel
python3 skills/shopify-store-products-lead-intel/scripts/run_actor.py \
  '{"storeUrls":["https://allbirds.com"],"maxProductsPerStore":10,"includeBestSellers":true,"includeStoreIntel":true}'

# 5. Technical SEO & AI-Search (GEO) Audit
python3 skills/seo-technical-audit-ai-geo/scripts/run_actor.py \
  '{"startUrls":["https://example.com"],"maxPages":10,"checkAiBots":true}'

# 6. SEC EDGAR 10-K/10-Q XBRL & Form 4 Insider Tracker
python3 skills/sec-edgar-filings-xbrl-form4/scripts/run_actor.py \
  '{"tickers":["NVDA","AAPL"],"formTypes":["10-K","10-Q","4"],"maxFilingsPerTicker":5}'
```

## Security & Privacy Notes

- All bundled Python runners use only the Python 3.9+ standard library (`urllib.request`, `json`, `argparse`, `csv`) with zero third-party packages.
- Credentials are read strictly from the `APIFY_TOKEN` environment variable and sent via the `Authorization: Bearer` request header (never embedded in query strings or source files).
- Every actor is read-only web extraction with no local filesystem mutation unless `--csv` is explicitly requested in `enrich_jobs.py`.

## Links

- **Apify Store Profile (10 Live Public Actors):** https://apify.com/clearstream
- **Official MCP Registry Server (`io.github.clearstream-api/clearstream-mcp` v1.1.0):** https://github.com/clearstream-api/clearstream-mcp
- **Interactive Docs & Live Catalog:** https://clearstream-api.github.io/clearstream-mcp/
- **MCP & n8n Production Templates:** https://github.com/clearstream-api/clearstream-apify-mcp-templates

## License

[MIT](LICENSE)
