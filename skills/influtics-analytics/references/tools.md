# Influtics MCP tools — analytics reference

Server: `influtics` (`https://mcp.influtics.com/mcp`, Streamable HTTP, OAuth).

Supported networks (13): TikTok, Instagram, YouTube, Facebook, Threads, Telegram, Pinterest, VK, OK, Dzen, Likee, Twitch, MAX. Use `platform` filters with these values (e.g. `["tiktok"]`, `["instagram", "youtube"]`).

## Analytics — real-time plus history

- `get_dashboard_metrics()` — Headline KPIs: total views, CPM, 30-day stats (history included).
- `get_analytics_overview({ from: "YYYY-MM-DD", to: "YYYY-MM-DD", platform?: string[], campaign?: string })` — Aggregated totals for any historical range.
  Example: `get_analytics_overview({ from: "2026-11-01", to: "2026-11-22" })`
- `get_analytics_by_day({ from, to, platform? })` — Daily increments time series: views, likes, saves added per day. Use for history charts and momentum.
- `get_analytics_for_date({ date: "YYYY-MM-DD" })` — Point-in-time snapshot: video-level rows for one historical date.

## Campaigns

- `list_campaigns()` — Campaign list with aggregated stats.
- `get_campaign_details(campaign_id)` — Detailed performance breakdown.

## Account

- `get_account_info()` — Organization info, subscription, usage.
- `check_limits()` — Rate limits and API key usage.

## Example flows

- Top TikTok this month:
  1. `get_analytics_overview({ from: "<month-start>", to: "<today>" })`
  2. `list_tracked_videos({ sort_field: "views", platform: ["tiktok"], page_size: 3 })`
- Campaign comparison:
  1. `list_campaigns()`
  2. `get_campaign_details(id)` for each candidate.
