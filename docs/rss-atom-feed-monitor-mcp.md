# RSS & Atom Feed Monitor MCP Server (Incremental Only-New & Digest)

- **Remote MCP Endpoint (Streamable HTTP)**: `https://datapipe-labs-1--rss-atom-feed-monitor-incremental-mcp.apify.actor/mcp`
- **Apify Store**: https://apify.com/datapipe_labs/rss-atom-feed-monitor-incremental-mcp
- **Live Example Task**: https://apify.com/datapipe_labs/rss-atom-feed-monitor-incremental-mcp/examples/rss-atom-feed-monitor-incremental-mcp-task
- **Runtime & Scope**: 512 MB RAM, zero proxies, zero browsers. Fetches public RSS 2.0, RSS 1.0, Atom 1.0, and JSON Feed 1.0/1.1 URLs only (never crawls linked article webpages).

## What It Solves

Monitor up to 50 RSS, Atom, and JSON feeds in scheduled n8n/Make workflows or pull live AI-ready news digests directly inside Claude Desktop, Cursor, or custom AI agents:

- **Incremental Only-New Memory + Conditional HTTP (`304 Not Modified`)**: Persist delivered item fingerprints (50,000-item rolling window) plus per-feed `ETag` and `Last-Modified` validators in a named Key-Value Store so recurring runs only return newly published items.
- **Cross-Feed Deduplication & Clean AI-Ready Output**: Normalizes timestamps to ISO 8601 UTC, strips `utm_*`/`fbclid`/`gclid` tracking parameters, removes HTML/scripts/tracking pixels, and outputs both `summaryText` and `summaryMarkdown`.
- **Filtering & Resilience**: Supports `includeKeywords`, `excludeKeywords`, bounded-timeout `includeRegex`, `sinceHours` / `sinceDate`, and graceful partial-failure isolation (a broken feed never breaks healthy feeds).
- **Strict SSRF & Size Guardrails**: Direct HTTP(S) only with DNS-pinned IP checks on every hop (blocks loopback/private/link-local/metadata IPs) and a strict 5 MB compressed/decompressed body cap.

## Available MCP Tools

| Tool Name | Description |
|---|---|
| `fetch_feeds` | Merge up to 20 public RSS/Atom/JSON feeds with keyword, regex, and time filters. Returns billed items, clean Markdown, and per-feed diagnostics. |
| `get_feed_digest` | Summarize up to 10 feeds into a single AI-ready Markdown digest with top headlines, source counts, and frequent tags (`$0.001` flat digest fee, no per-item charges). |
| `list_supported_options` | List supported feed formats, filters, and safety limits without fetching external feeds or charging an event. |

## Client Configuration

```json
{
  "mcpServers": {
    "datapipe-rss-monitor": {
      "url": "https://datapipe-labs-1--rss-atom-feed-monitor-incremental-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Pricing (Pay-Per-Event)

| Event | Price | Notes |
|---|---|---|
| New feed item delivered (`feed-item`) | `$1.00 / 1,000` items (Free tier; down to `$0.70 / 1,000` on Gold) | Previously seen, duplicate, and filtered-out items are `$0`. |
| Feed digest summary (`feed-digest`) | `$0.001 / digest` | Flat fee for `get_feed_digest` / `POST /digest` without per-item charges. |
| Export file generated (`file-exported`) | `$0.005 / file` | Optional CSV, styled Excel (`.xlsx`), JSON, JSONL, or Markdown exports. |
| Actor start (`apify-actor-start`) | `$0.00005` | Standard Apify platform start event. |
