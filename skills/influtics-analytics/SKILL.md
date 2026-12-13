---
name: influtics-analytics
description: Query Influtics influencer analytics across TikTok, Instagram, YouTube, Facebook, Threads, Telegram, Pinterest, VK, OK, Dzen, Likee — totals, daily breakdowns, dashboard metrics, campaign details and performance. Use when the user asks how campaigns performed, for campaign details, top videos, views by platform, engagement, CPM, or any stats over a date range.
license: MIT
metadata:
  author: influtics
  version: "1.0"
---

# Influtics — Analytics

Answer analytics questions in plain language across all 11 supported networks: TikTok, Instagram, YouTube, Facebook, Threads, Telegram, Pinterest, VK, OK, Dzen, Likee. Pick the right tool; the user
never needs to know tool names.

## Tools (via `influtics` MCP server)

- `get_dashboard_metrics` — Headline KPIs: views, CPM, 30-day stats. Use for "how are we doing?".
- `get_analytics_overview` — Aggregated totals for a date range. Args: `from`, `to` (YYYY-MM-DD). Use for "last week / last 30 days".
- `get_analytics_by_day` — Daily breakdown of views, likes, saves. Use for trends and charts.
- `get_analytics_for_date` — Video-level analytics for one specific date.
- `list_campaigns` — Campaign list with aggregated stats.
- `get_campaign_details` — Detailed campaign performance breakdown.
- `get_account_info` — Organization info, subscription, usage.
- `check_limits` — Rate limits and API key usage.

## Workflow

1. "How did we do over the last 30 days?" →
   `get_analytics_overview(from: "<30d ago>", to: "<today>")` then
   `list_tracked_videos(sort_field: "views", page_size: 3)` for the top list.
2. "TikTok vs YouTube?" → `get_analytics_overview` with platform filter, or
   compare `get_analytics_by_day` series per platform.
3. "Which campaign won?" → `list_campaigns`, then `get_campaign_details` for
   the top two.
4. Always include the date range you queried in the answer.

See [tools reference](references/tools.md) for argument shapes.

## Rules

- Dates are YYYY-MM-DD. If the user says "this month", compute from/to explicitly.
- Never sum across pages by hand-waving — use the overview totals the tool returns.
- If data is empty, say which range/organization you checked and suggest tracking more videos via `track_video`.
