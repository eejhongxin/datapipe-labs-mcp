# DataPipe Labs — Hosted Remote MCP Servers (Streamable HTTP)

Lightweight, zero-proxy **remote Model Context Protocol (MCP)** servers hosted on [Apify Standby](https://apify.com/datapipe_labs). Connect directly from **Claude Desktop**, **Cursor**, **Windsurf**, **VS Code**, **n8n**, or any Streamable HTTP MCP client — no local Docker container or scraping proxy setup required.

> This repository hosts public documentation, client configuration examples, and [Official MCP Registry](https://registry.modelcontextprotocol.io/) `server.json` manifests for DataPipe Labs' managed MCP endpoints.

---

## Available Remote MCP Servers

| Server | Streamable HTTP Endpoint | Tools | Transparent PPE Pricing | Try in 3s |
|---|---|---|---|---|
| **[Dataset Merge, Dedupe & Clean](./docs/dataset-merge-dedupe-clean-mcp.md)** | `https://datapipe-labs-1--dataset-merge-dedupe-clean-mcp.apify.actor/mcp` | `transform_and_dedupe_dataset`<br>`inspect_dataset_schema`<br>`suppress_or_enrich_leads` | `$0.50 / 1,000` clean output rows (duplicates & filtered rows are `$0`) | [Store](https://apify.com/datapipe_labs/dataset-merge-dedupe-clean-mcp) · [Example Task](https://apify.com/datapipe_labs/dataset-merge-dedupe-clean-mcp/examples/google-maps-leads-dedupe-crm-suppression-styled-excel-export) |
| **[UK Government Tenders (OCDS)](./docs/uk-gov-tenders-mcp.md)** | `https://datapipe-labs-1--uk-gov-tenders-fts-contracts-finder-mcp.apify.actor/mcp` | `search_uk_tenders`<br>`get_tender_market_summary`<br>`list_common_cpv_sectors` | `$2.50 / 1,000` tender notices · `$0.001` market summary | [Store](https://apify.com/datapipe_labs/uk-gov-tenders-fts-contracts-finder-mcp) · [Example Task](https://apify.com/datapipe_labs/uk-gov-tenders-fts-contracts-finder-mcp/examples/uk-public-it-software-tenders-gbp-excel-export) |
| **[Germany Jobs (Arbeitsagentur)](./docs/germany-jobs-arbeitsagentur-mcp.md)** | `https://datapipe-labs-1--germany-jobs-arbeitsagentur-api-mcp.apify.actor/mcp` | `search_germany_jobs`<br>`get_germany_job_market_summary`<br>`list_germany_job_filters` | `$0.69 / 1,000` job listings · `$0.001` market summary | [Store](https://apify.com/datapipe_labs/germany-jobs-arbeitsagentur-api-mcp) · [Example Task](https://apify.com/datapipe_labs/germany-jobs-arbeitsagentur-api-mcp/examples/berlin-software-tech-jobs-with-eur-salary-excel-export) |
| **[RSS & Atom Feed Monitor](./docs/rss-atom-feed-monitor-mcp.md)** | `https://datapipe-labs-1--rss-atom-feed-monitor-incremental-mcp.apify.actor/mcp` | `fetch_feeds`<br>`get_feed_digest`<br>`list_supported_options` | `$1.00 / 1,000` new items · `$0.001` digest (seen/filtered `$0`) | [Store](https://apify.com/datapipe_labs/rss-atom-feed-monitor-incremental-mcp) · [Example Task](https://apify.com/datapipe_labs/rss-atom-feed-monitor-incremental-mcp/examples/rss-atom-feed-monitor-incremental-mcp-task) |
| **[ATS Jobs Monitor (Greenhouse, Lever, Ashby)](./docs/ats-jobs-monitor-mcp.md)** | `https://datapipe-labs-1--ats-jobs-monitor-greenhouse-lever-ashby-mcp.apify.actor/mcp` | `search_company_jobs`<br>`get_company_hiring_summary`<br>`list_supported_ats` | `$1.50 / 1,000` jobs · `$0.001` summary (unchanged/filtered `$0`) | [Store](https://apify.com/datapipe_labs/ats-jobs-monitor-greenhouse-lever-ashby-mcp) · [Example Task](https://apify.com/datapipe_labs/ats-jobs-monitor-greenhouse-lever-ashby-mcp/examples/ats-jobs-monitor-greenhouse-lever-ashby-mcp-task) |

---

## Quick Start

### 1. Get an Apify API Token
Create a free Apify account (includes monthly platform credits) and copy your API token from **Apify Console → Settings → Integrations** (`https://console.apify.com/settings/integrations`).

### 2. Connect in Cursor / VS Code / Native Streamable HTTP Clients

Add one or all three servers to `.cursor/mcp.json` or your MCP client config:

```json
{
  "mcpServers": {
    "datapipe-dataset-cleaner": {
      "url": "https://datapipe-labs-1--dataset-merge-dedupe-clean-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "datapipe-uk-gov-tenders": {
      "url": "https://datapipe-labs-1--uk-gov-tenders-fts-contracts-finder-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "datapipe-germany-jobs": {
      "url": "https://datapipe-labs-1--germany-jobs-arbeitsagentur-api-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "datapipe-rss-monitor": {
      "url": "https://datapipe-labs-1--rss-atom-feed-monitor-incremental-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "datapipe-ats-jobs": {
      "url": "https://datapipe-labs-1--ats-jobs-monitor-greenhouse-lever-ashby-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### 3. Connect in Claude Desktop (via `mcp-remote`)

If your desktop client requires a local `stdio` bridge for header-authenticated remote HTTP servers:

```json
{
  "mcpServers": {
    "datapipe-dataset-cleaner": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://datapipe-labs-1--dataset-merge-dedupe-clean-mcp.apify.actor/mcp",
        "--header",
        "Authorization: Bearer ${APIFY_TOKEN}"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

---

## Server Guides

- [Dataset Merge, Dedupe & Clean MCP Guide](./docs/dataset-merge-dedupe-clean-mcp.md) — Multi-source ETL, URL/email/domain/phone/fuzzy dedupe, lossless `merge_fill_empty`, VLOOKUP & CRM anti-join, styled `.xlsx`/Parquet export.
- [UK Government Tenders MCP Guide](./docs/uk-gov-tenders-mcp.md) — Live UK Find a Tender (FTS) & Contracts Finder OCDS APIs (Open Government Licence v3.0), GBP budgets, CPV sector filters, market summaries.
- [Germany Jobs (Arbeitsagentur) MCP Guide](./docs/germany-jobs-arbeitsagentur-mcp.md) — Official German Federal Employment Agency (`arbeitsagentur.de`) public job search, English JSON schema, disclosed EUR salary ranges, coordinates, incremental KVS mode.
- [RSS & Atom Feed Monitor MCP Guide](./docs/rss-atom-feed-monitor-mcp.md) — Monitor up to 50 RSS 2.0 / Atom / JSON Feeds with incremental only-new KVS memory, conditional `304 Not Modified`, keyword/regex filters, and AI Markdown digests.
- [ATS Jobs Monitor MCP Guide](./docs/ats-jobs-monitor-mcp.md) — Monitor up to 50 target company career boards across Greenhouse, Lever, and Ashby with unified English JSON, complete-snapshot new/updated/closed diff, and hiring summaries.

---

## Official MCP Registry Manifests

Validated `server.json` manifests (schema `2025-12-11`) are maintained under [`registry/`](./registry/):

- [`registry/dataset-merge-dedupe-clean-mcp.server.json`](./registry/dataset-merge-dedupe-clean-mcp.server.json) (`io.github.eejhongxin/dataset-merge-dedupe-clean-mcp`)
- [`registry/uk-gov-tenders-mcp.server.json`](./registry/uk-gov-tenders-mcp.server.json) (`io.github.eejhongxin/uk-gov-tenders-mcp`)
- [`registry/germany-jobs-arbeitsagentur-mcp.server.json`](./registry/germany-jobs-arbeitsagentur-mcp.server.json) (`io.github.eejhongxin/germany-jobs-arbeitsagentur-mcp`)
- [`registry/rss-atom-feed-monitor-mcp.server.json`](./registry/rss-atom-feed-monitor-mcp.server.json) (`io.github.eejhongxin/rss-atom-feed-monitor-mcp`)
- [`registry/ats-jobs-monitor-mcp.server.json`](./registry/ats-jobs-monitor-mcp.server.json) (`io.github.eejhongxin/ats-jobs-monitor-mcp`)

---

## Feedback & Issues

Have an edge case, schema suggestion, or dataset format request? Open an issue in this repository or visit [DataPipe Labs on Apify Store](https://apify.com/datapipe_labs).
