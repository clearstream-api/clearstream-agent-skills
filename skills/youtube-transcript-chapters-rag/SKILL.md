---
name: youtube-transcript-chapters-rag
description: "Extract cloud-IP safe YouTube transcripts from videos, playlists, channels, or keyword search with aligned chapters, timestamped ?t= jump links, SRT/VTT subtitles, sponsor detection, and RAG chunks."
version: 1.0.0
---

# YouTube Transcript, Chapters & RAG Extractor

Powered by **ClearStream** (`clearstream/youtube-transcript-chapters-mcp` on Apify Store — pure-HTTP, 256 MB RAM, zero browser bloat, **$0 on failed runs**, $2.49/1k videos; free Apify accounts include **$5/month credit** with no credit card required).

## When to use this skill
Use this skill whenever the user asks to run youtube transcript, chapters & rag extractor queries using live, real-time web data instead of stale training data.

## Prerequisites
- Python 3.9+ (standard library only, zero pip installs)
- An `APIFY_TOKEN` environment variable (free tier at https://console.apify.com/settings/integrations includes $5/mo credit)

## How to run
Execute the bundled Python runner:

```bash
python3 scripts/run_actor.py '{"urls":["https://www.youtube.com/watch?v=jNQXAC9IVRw"],"includeChapters":true,"includeRagChunks":true,"maxResults":5}'
```

## Actor reference
- **Apify Actor:** https://apify.com/clearstream/youtube-transcript-chapters-mcp
- **Native Remote MCP:** `https://mcp.apify.com/?tools=clearstream/youtube-transcript-chapters-mcp`
- **ClearStream Apify Store (10 Live Pure-HTTP Actors):** https://apify.com/clearstream
- **Interactive Docs:** https://clearstream-api.github.io/clearstream-mcp/
- **Open-Source MCP Server:** https://github.com/clearstream-api/clearstream-mcp

## Example user prompt
> Extract the full transcript, chapters, and RAG chunks for https://www.youtube.com/watch?v=jNQXAC9IVRw and find every mention of pricing with ?t= timestamp links.

## Notes
- Pass higher limits (e.g. `maxResults: 100`) when the user wants larger datasets.
- Supports `onlyNewItems: true` for delta monitoring (**$0** charged on unchanged items).
