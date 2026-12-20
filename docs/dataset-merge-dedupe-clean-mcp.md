# Dataset Merge, Dedupe & Clean MCP Server

- **Remote MCP Endpoint (Streamable HTTP)**: `https://datapipe-labs-1--dataset-merge-dedupe-clean-mcp.apify.actor/mcp`
- **Apify Store**: https://apify.com/datapipe_labs/dataset-merge-dedupe-clean-mcp
- **Live Example Task**: https://apify.com/datapipe_labs/dataset-merge-dedupe-clean-mcp/examples/google-maps-leads-dedupe-crm-suppression-styled-excel-export
- **Runtime**: 512 MB RAM, zero proxies, streaming Python ETL (~14.3 MB peak RSS on 10,000 rows)

## What It Solves

Post-process messy outputs from web scrapers (Google Maps, B2B directories, e-commerce catalogs) or spreadsheets in a single tool call or n8n node:

- Combine multiple Apify Dataset IDs, public CSV/TSV/Excel/JSON/JSONL/Parquet URLs, public Google Sheets links, or inline JSON arrays.
- Normalize URLs (strip `http/https`, `www.`, trailing slashes, `utm_*`, `fbclid`, `gclid`), emails (`mailto:`, case, Gmail dots/`+alias`), root domains, phone digits, or RapidFuzz fuzzy similarity before deduplicating.
- Use `merge_fill_empty` so missing phone numbers, emails, or cities on duplicate row #1 are filled from duplicate row #2 instead of discarded.
- Run VLOOKUP enrichments (`left` / `inner` join) or CRM suppression (`anti` join) before paying for downstream enrichment.
- Persist seen hashes in a named Key-Value Store (`incrementalStore`) for "only-new" scheduled pipelines.
- Export to Apify Dataset plus downloadable UTF-8 BOM CSV, styled Excel (`.xlsx`), JSON, JSONL, Parquet, or Markdown.

## Available MCP Tools

| Tool Name | Description |
|---|---|
| `transform_and_dedupe_dataset` | Merge, flatten, clean, filter, deduplicate (exact, normalized, URL, email, domain, phone, or fuzzy), sort, and transform rows from Apify Dataset IDs, public file URLs, or inline JSON arrays. |
| `inspect_dataset_schema` | Profile columns, inferred data types, null rates, and sample rows from an Apify Dataset ID, public file URL, or inline JSON rows. |
| `suppress_or_enrich_leads` | Join a primary dataset against a secondary lookup table (`left`/`inner` VLOOKUP) or remove rows present in a CRM suppression list (`anti` join) using smart email/domain/URL/phone matching. |

## Client Configuration

```json
{
  "mcpServers": {
    "datapipe-dataset-cleaner": {
      "url": "https://datapipe-labs-1--dataset-merge-dedupe-clean-mcp.apify.actor/mcp",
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
| Clean output row (`row-output`) | `$0.50 / 1,000` rows (Free tier; down to `$0.35 / 1,000` on Gold) | Duplicate and filtered-out rows are `$0`. |
| Export file generated (`file-exported`) | `$0.005 / file` | Only charged when requesting downloadable files in Key-Value Store. |
| Actor start (`apify-actor-start`) | `$0.00005` | Standard Apify platform start event. |
