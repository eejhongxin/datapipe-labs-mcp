# Germany Jobs MCP Server (Arbeitsagentur API)

- **Remote MCP Endpoint (Streamable HTTP)**: `https://datapipe-labs-1--germany-jobs-arbeitsagentur-api-mcp.apify.actor/mcp`
- **Apify Store**: https://apify.com/datapipe_labs/germany-jobs-arbeitsagentur-api-mcp
- **Live Example Task**: https://apify.com/datapipe_labs/germany-jobs-arbeitsagentur-api-mcp/examples/berlin-software-tech-jobs-with-eur-salary-excel-export
- **Runtime & Compliance**: 512 MB RAM, zero proxies, public German Federal Employment Agency (`arbeitsagentur.de`) `pc/v6/jobs` list endpoint only; strips email/phone strings from text fields (no detail-page or personal-contact scraping).

## What It Solves

Query 1M+ live public German job listings from Bundesagentur für Arbeit (`arbeitsagentur.de`) with clean English field names and structured EUR salary metadata:

- Normalizes German API fields into clean English keys while preserving original German job titles and employer names.
- Parses disclosed EUR salary ranges cleanly (`salaryMinEur`, `salaryMaxEur`, `salaryPeriod` as `hour` / `month` / `year`) without distorting periods.
- Extracts city, multi-city locations, postal code, region, and latitude/longitude coordinates.
- Supports incremental "only-new" scheduled runs via Key-Value Store and optional CSV / styled Excel (`.xlsx`) / JSON / JSONL / Markdown exports.

## Available MCP Tools

| Tool Name | Description |
|---|---|
| `search_germany_jobs` | Search public German listings on Arbeitsagentur. Returns a Markdown table plus structured jobs and delivery statistics. |
| `get_germany_job_market_summary` | Get total listings, leading cities, top employers, and distributions for a German job market query using native BA facets. |
| `list_germany_job_filters` | List supported filter names, enum values, and limits without requesting jobs or charging a data event. |

## Client Configuration

```json
{
  "mcpServers": {
    "datapipe-germany-jobs": {
      "url": "https://datapipe-labs-1--germany-jobs-arbeitsagentur-api-mcp.apify.actor/mcp",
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
| Germany job listing (`job-listing`) | `$0.69 / 1,000` listings (Free tier; down to `$0.48 / 1,000` on Gold) | Charged per delivered job listing. |
| Market summary (`market-summary`) | `$0.001 / summary` | Charged once per `get_germany_job_market_summary` call. |
| Export file generated (`file-exported`) | `$0.005 / file` | Only charged when requesting downloadable files. |
| Actor start (`apify-actor-start`) | `$0.00005` | Standard Apify platform start event. |
