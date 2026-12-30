# Influtics MCP tools — shared reports reference

Server: `influtics` (`https://mcp.influtics.com/mcp`, Streamable HTTP, OAuth).

Supported networks (13): TikTok, Instagram, YouTube, Facebook, Threads, Telegram, Pinterest, VK, OK, Dzen, Likee, Twitch, MAX — reports can filter by any of these.

## Shared Reports

- `create_shared_report({ name, filters })` — Create a saved filter set.
  Returns: `{ slug, public_url }`. Share `public_url` with clients (no login needed).
  Example: `create_shared_report({ name: "Top TikTok last 30d" })`
- `list_shared_reports()` — Every shared report for the current organization.
- `get_shared_report_stats({ slug })` — KPI summary: totals + 30-day metrics.
  Example: `get_shared_report_stats({ slug: "q3-launch" })`
- `get_shared_report_data({ slug, page_size?: number, sort_field?: "views", page?: number })` — Paginated video rows.
  Example: `get_shared_report_data({ slug: "q3-launch", page_size: 5, sort_field: "views" })`

## Example flow

User: "Show me totals and top 5 from the Q3 launch report"

1. `get_shared_report_stats({ slug: "q3-launch" })`
2. `get_shared_report_data({ slug: "q3-launch", page_size: 5, sort_field: "views" })`
3. Present: report link, totals (videos, views, engagement), then numbered top-5 with views.
