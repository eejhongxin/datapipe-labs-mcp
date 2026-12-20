# UK Government Tenders MCP Server (Find a Tender & Contracts Finder)

- **Remote MCP Endpoint (Streamable HTTP)**: `https://datapipe-labs-1--uk-gov-tenders-fts-contracts-finder-mcp.apify.actor/mcp`
- **Apify Store**: https://apify.com/datapipe_labs/uk-gov-tenders-fts-contracts-finder-mcp
- **Live Example Task**: https://apify.com/datapipe_labs/uk-gov-tenders-fts-contracts-finder-mcp/examples/uk-public-it-software-tenders-gbp-excel-export
- **Data Licensing**: Official UK Find a Tender (FTS) and Contracts Finder OCDS APIs (Open Government Licence v3.0)

## What It Solves

Give AI agents, GovTech analysts, and B2B bid teams structured access to live UK public-sector procurement opportunities, contract awards, and pipeline notices without wrangling raw nested OCDS JSON:

- Queries both **Find a Tender (high-value notices)** and **Contracts Finder (lower-threshold notices)** in one unified schema.
- Filter by keyword, 2-digit/full CPV sector code, GBP min/max budget, buyer organization, UK region, notice stage (`tender`, `award`, `planning`), SME suitability, and lookback days.
- Supports incremental "only-new" scheduled runs via Key-Value Store and optional CSV / styled Excel (`.xlsx`) / JSON / JSONL / Markdown exports.

## Available MCP Tools

| Tool Name | Description |
|---|---|
| `search_uk_tenders` | Search live UK government public procurement notices across official Find a Tender (FTS) and Contracts Finder OCDS APIs with keyword, CPV, GBP budget, buyer, region, stage, and SME filters. |
| `get_tender_market_summary` | Generate a UK public procurement market intelligence summary (total GBP contract value, top public-sector buyers, top CPV sectors, and portal counts). |
| `list_common_cpv_sectors` | Return a quick reference of common 2-digit UK/EU CPV procurement sector prefixes (IT, Software, Construction, Medical, Consulting, etc.) for use with `search_uk_tenders`. |

## Client Configuration

```json
{
  "mcpServers": {
    "datapipe-uk-gov-tenders": {
      "url": "https://datapipe-labs-1--uk-gov-tenders-fts-contracts-finder-mcp.apify.actor/mcp",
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
| UK tender notice (`tender-notice`) | `$2.50 / 1,000` notices (Free tier; down to `$1.75 / 1,000` on Gold) | Charged per clean, normalized notice delivered. |
| Market summary (`market-summary`) | `$0.001 / summary` | Charged once per `get_tender_market_summary` call. |
| Export file generated (`file-exported`) | `$0.005 / file` | Only charged when requesting downloadable files. |
| Actor start (`apify-actor-start`) | `$0.00005` | Standard Apify platform start event. |
