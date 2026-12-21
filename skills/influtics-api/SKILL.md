---
name: influtics-api
description: "Use the Influtics REST API directly at api.influtics.com/v1 with a Bearer API key when the MCP server is unavailable or the user needs code-level integration. Covers authentication, tracking videos, reading stats, the error envelope, and where to find exact endpoint schemas at docs.influtics.com (every page is also served as Markdown by appending .md)."
license: MIT
metadata:
  author: influtics
  version: "1.0"
---

# Influtics — REST API

The `influtics` MCP server (`https://mcp.influtics.com/mcp`) is the default way
to work with Influtics data in this plugin. Use this skill when the user needs
the raw REST API instead: writing code, curl examples, automation, or when MCP
is not available.

## Docs

- Site: <https://docs.influtics.com>
- Every page is also served as raw Markdown: append `.md` to the URL, e.g.
  <https://docs.influtics.com/api-reference/videos/track.md>. Fetch that when
  you need exact request/response schemas instead of guessing.

## Auth

- Base URL: `https://api.influtics.com/v1`
- Header: `Authorization: Bearer <YOUR_API_KEY>`
- The key is created in the Influtics dashboard → Settings → API Keys
  (<https://app.influtics.com/login>).
- Never ask for the user's Influtics password, never echo a key back, and in
  code read it from the environment (`INFLUTICS_API_KEY`).

## Core endpoints

- `GET /v1/account/usage` — verify auth and read usage.
- `POST /v1/videos/track` — track videos; body
  `{ "videos": [{ "url": "https://www.tiktok.com/@user/video/123" }] }`
  (optional per-video fields like `tags` and `ecpm`), up to 50 videos per call.
- `GET /v1/videos/stats` — stats for tracked videos.
- Bloggers, trends, payouts and the rest: <https://docs.influtics.com/api-reference/>

## Errors

All errors share the envelope
`{ "success": false, "error": { "code", "message", "request_id" } }`.

## Rules

- Prefer the MCP server for interactive analytics questions; use REST for
  code, batch imports and automation.
- Never invent endpoint paths, parameters or response fields — check the docs
  (`.md` export) first.
- Never commit API keys; they belong in environment variables or a secret store.
