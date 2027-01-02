# Influtics Plugin

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-influtics-influtics-plugin-41cf23d3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-influtics-influtics-plugin-41cf23d3)

[![Glama MCP server](https://glama.ai/mcp/servers/Influtics/influtics-plugin/badge)](https://glama.ai/mcp/servers/Influtics/influtics-plugin) [![Influtics MCP connector](https://glama.ai/mcp/connectors/io.github.Influtics/influtics/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Influtics/influtics)

Connect your Influtics influencer marketing data to Grok Build, Claude, Cursor, Codex, and any MCP-compatible AI assistant.

- **MCP server:** `https://mcp.influtics.com/mcp` (Streamable HTTP, OAuth — sign in with your Influtics account, pick an organization)
- **Platforms (13):** TikTok, Instagram, YouTube, Facebook, Threads, Telegram, Pinterest, VK, OK, Dzen, Likee, Twitch, MAX — single videos by URL on all 13; creator-profile tracking where the platform API allows it
- **Tracking modes:** single videos by URL (`track_video`) + full creator profiles (tracked in Influtics dashboard, queried here)
- **Standard:** [Agent Plugins 1.0.0](https://agent-plugins.org/specification) (`plugin.json` + `mcp.json` + `skills/`)
- **18 tools:** video tracking, creator profiles, analytics (real-time + history), campaign details, account, shared reports

## What you can do

- **View creator profiles** — audience metrics, engagement, follower demographics via `get_blogger_details`
- **View campaign details** — performance breakdown per campaign via `get_campaign_details`, list via `list_campaigns`
- **History, not just now** — daily increments stored per video: range totals, per-day time series, point-in-time snapshots, 30-day stats

## Install

**Grok Build:** submit this repo URL at `https://grok-build.directory/plugins/new` (Auto → GitHub), or install manually:

```json
{
  "mcpServers": {
    "influtics": {
      "type": "streamable-http",
      "url": "https://mcp.influtics.com/mcp"
    }
  }
}
```

**Claude Code:** native plugin via our marketplace (skills + MCP together):

```bash
claude plugin marketplace add Influtics/influtics-plugin
claude plugin install influtics@influtics
```

Or MCP-only (any MCP client):

```bash
claude mcp add influtics --transport streamable-http https://mcp.influtics.com/mcp
```

Then: sign in in the browser window → select organization → ask about your data.

## Try

- "Connect me to the Influtics MCP server and show me my top performing tracked videos this month."
- "Show me totals and top 5 videos from the Q3 launch shared report."
- "Track this TikTok https://www.tiktok.com/@user/video/123"
- "Show me the creator profile for @username on TikTok with engagement rate"
- "Show me campaign details for our spring launch — top videos and KPIs"
- "How did views grow per platform over the last 30 days vs the prior 30?"

## Layout

```text
influtics-plugin/
├── plugin.json                 # Agent Plugins (Open Plugins) manifest
├── mcp.json                    # Agent Plugins MCP (streamable-http)
├── skills/                     # shared by both formats
│   ├── influtics-track/SKILL.md        # track/untrack/list/stats + blogger lookup
│   ├── influtics-analytics/SKILL.md   # totals, daily, dashboard, campaigns
│   ├── influtics-reports/SKILL.md     # shared reports + public links
│   ├── influtics-api/SKILL.md         # direct REST API (api.influtics.com) + docs pointers
│   └── influtics-webhooks/SKILL.md    # receive + verify signed webhook deliveries
├── .claude-plugin/
│   ├── plugin.json             # Claude Code manifest
│   └── marketplace.json        # Claude Code marketplace (this repo)
├── .mcp.json                   # Claude Code MCP (type http)
├── LICENSE
└── README.md
```

Follows the [Open Plugins / Agent Plugins](https://agent-plugins.org) standard scanned by grok-build.directory: fixed `skills/` location, `SKILL.md` per skill, remote `mcp.json` with no embedded secrets.

## Listed on Glama

The Influtics MCP server and connector are listed on Glama:

- Server listing: https://glama.ai/mcp/servers/Influtics/influtics-plugin
- Connector: https://glama.ai/mcp/connectors/io.github.Influtics/influtics

On Glama you can browse the server's tools and check its quality score, or test the server online using [MCP Inspector](https://glama.ai/mcp/inspector).

[![BestMCPServers](https://bestmcpservers.ai/badges/listed-light.svg)](https://bestmcpservers.ai)

## Gemini CLI extension

This repository is also a Gemini CLI extension (`gemini-extension.json`), installable from the Gemini CLI extension gallery or directly with:

```bash
gemini extensions install https://github.com/Influtics/influtics-plugin
```

## Privacy and support

- **Privacy Policy:** https://www.influtics.com/privacy/
- **Support contact:** ceo@influtics.com (or https://www.influtics.com)
