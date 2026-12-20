# ATS Jobs Monitor MCP Server (Greenhouse, Lever & Ashby)

- **Remote MCP Endpoint (Streamable HTTP)**: `https://datapipe-labs-1--ats-jobs-monitor-greenhouse-lever-ashby-mcp.apify.actor/mcp`
- **Apify Store**: https://apify.com/datapipe_labs/ats-jobs-monitor-greenhouse-lever-ashby-mcp
- **Live Example Task**: https://apify.com/datapipe_labs/ats-jobs-monitor-greenhouse-lever-ashby-mcp/examples/ats-jobs-monitor-greenhouse-lever-ashby-mcp-task
- **Runtime & Scope**: 512 MB RAM, zero proxies, zero browsers. Reads official public JSON job-board APIs for Greenhouse, Lever (US & EU), and Ashby only (strict hardcoded ATS hostname allowlist, no login walls or candidate PII).

## What It Solves

Monitor public career boards across up to 50 target companies (e.g., `greenhouse:discord`, `lever:tinybird`, `ashby:coder`, or public board URLs) in scheduled n8n/Make pipelines or query live hiring snapshots directly from Claude Desktop, Cursor, or AI agents:

- **Three Major ATS Platforms, One Clean English Schema**: Normalizes Greenhouse, Lever, and Ashby into consistent fields (`companySlug`, `title`, `department`, `team`, `locations`, `workplaceType`, `employmentType`, disclosed `salaryMin`/`salaryMax`/`salaryCurrency`/`salaryPeriod`/`salaryRaw`, UTC timestamps, `jobUrl`, `applyUrl`). Never fabricates salary or remote status when absent from source data.
- **Complete-Snapshot 3-State Diff (`new` / `updated` / `closed`)**: Persistent KVS checkpoints emit `closed` jobs ONLY after a board returns a complete, error-free snapshot (`isCompleteSnapshot: true`) — preventing false closures during transient network issues.
- **512 MB Streaming Architecture**: Uses `ijson` incremental JSON parsing + disk-backed SQLite spooling and a 25 MB response cap so large Ashby boards stay safely inside 512 MB RAM.

## Available MCP Tools

| Tool Name | Description |
|---|---|
| `search_company_jobs` | Read up to 10 public ATS boards (Greenhouse, Lever, Ashby) with keyword, location, department, workplace, salary, and freshness filters. Returns billed items, concise Markdown table, and per-board diagnostics. |
| `get_company_hiring_summary` | Summarize open role counts, top departments, top locations, workplace breakdown, and salary disclosure rate across up to 10 target boards (`$0.001` flat summary fee, no per-job charges). |
| `list_supported_ats` | List supported ATS formats, example board targets, and safety limits without making network requests or charging a fee. |

## Client Configuration

```json
{
  "mcpServers": {
    "datapipe-ats-jobs": {
      "url": "https://datapipe-labs-1--ats-jobs-monitor-greenhouse-lever-ashby-mcp.apify.actor/mcp",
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
| Job listing or change (`job-listing`) | `$1.50 / 1,000` delivered jobs (Free tier; down to `$1.05 / 1,000` on Gold) | Unchanged and filtered-out jobs are `$0`. |
| Company hiring summary (`board-summary`) | `$0.001 / summary` | Flat fee for `get_company_hiring_summary` / `POST /summary`. |
| Export file generated (`file-exported`) | `$0.005 / file` | Optional CSV, styled Excel (`.xlsx`), JSON, JSONL, or Markdown exports. |
| Actor start (`apify-actor-start`) | `$0.00005` | Standard Apify platform start event. |
