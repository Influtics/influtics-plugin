# Influtics MCP tools — tracking reference

Server: `influtics` (`https://mcp.influtics.com/mcp`, Streamable HTTP, OAuth).

## Video Tracking

- `track_video(urls: string[])` — Start tracking up to 10 videos by URL.
  Example: `track_video(["https://www.tiktok.com/@user/video/123"])`
- `untrack_video(video_id | url)` — Stop tracking one video.
- `update_videos_by_url(url, { notes?, campaign?, tags?, budget?, status? })` — Edit metadata.
- `list_tracked_videos({ sort_field?: "views" | "likes" | "engagement", platform?: string[], page_size?: number, page?: number })` — Paginated, sortable list.
  Example: `list_tracked_videos({ sort_field: "views", platform: ["tiktok"], page_size: 3 })`
- `get_video_stats(video_id | url)` — Views, likes, comments, reposts, engagement rate.

## Blogger Insights

- `get_blogger_details({ username, platform })` — Profile & audience metrics.

## Notes

- Supported: TikTok, YouTube, Instagram + 8 more networks, same URL flow.
- `youtu.be` short links are accepted as-is.
- If a video is unknown, `track_video` first, then query stats.
