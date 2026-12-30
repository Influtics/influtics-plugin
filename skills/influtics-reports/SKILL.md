---
name: influtics-reports
description: Create, list, and query Influtics shared reports across TikTok, Instagram, YouTube, Facebook, Threads, Telegram, Pinterest, VK, OK, Dzen, Likee, Twitch, MAX — saved filter sets with shareable public links. Use when the user wants a client-ready link, saved view, KPI totals for a report, or paginated video rows from a report.
license: MIT
metadata:
  author: influtics
  version: "1.0"
---

# Influtics — Shared Reports

Shared reports are saved filter sets with a public read-only link spanning all 13 networks (TikTok, Instagram, YouTube, Facebook, Threads, Telegram, Pinterest, VK, OK, Dzen, Likee, Twitch, MAX). Clients can
view stats without an Influtics login.

## Tools (via `influtics` MCP server)

- `create_shared_report` — Create a saved filter set, returns a shareable public link.
- `list_shared_reports` — List every shared report for the current organization.
- `get_shared_report_stats` — KPI summary (totals + 30-day metrics) for one report. Arg: `slug`.
- `get_shared_report_data` — Paginated video rows from a report. Args: `slug`, `page_size`, `sort_field` (e.g. `views`).

## Workflow

1. "Make a report for Top TikTok last 30d" → `create_shared_report` with the
   requested filters, return the public link.
2. "Show me totals + top 5 from the Q3 launch report" →
   `get_shared_report_stats(slug: "q3-launch")` then
   `get_shared_report_data(slug: "q3-launch", page_size: 5, sort_field: "views")`.
3. "What reports do we have?" → `list_shared_reports`.

See [tools reference](references/tools.md) for argument shapes.

## Rules

- Slugs are URL-safe identifiers — copy them exactly, never guess.
- When presenting a report, always show: link, KPI totals, and top videos with views.
- Do not expose non-public filters or internal notes beyond what the tools return.
