---
name: influtics-webhooks
description: "Receive and verify Influtics webhook deliveries (video.created, video.deleted, stats.updated, creator.tracked) on your own HTTPS endpoint. Use when the user wants push notifications for tracked content changes, is implementing a webhook handler, needs to verify the X-Influtics-Signature HMAC, or is debugging missed, duplicated or retried deliveries. Full reference: docs.influtics.com/api-reference/webhooks."
license: MIT
metadata:
  author: influtics
  version: "1.0"
---

# Influtics — Webhooks

Influtics `POST`s signed JSON events to one HTTPS endpoint per organization.
Endpoints are configured in the dashboard (**Settings → Integrations →
Webhooks**), not through the REST API, so there is no API key in the delivery
flow — each endpoint has its own signing secret instead.

Full reference: <https://docs.influtics.com/api-reference/webhooks>
(raw Markdown: <https://docs.influtics.com/api-reference/webhooks.md>).

## The delivery

```http
POST https://your-endpoint.example.com/influtics
Content-Type: application/json
X-Influtics-Event: video.created
X-Influtics-Delivery-Id: 3f2b0c9e-1c1a-4a1e-9a3a-2f5a0f1b7c11
X-Influtics-Signature: ts=1763456122;h1=9f86d0…f00a08
User-Agent: Influtics-Webhooks/1.0
```

Body: `{ id, type, organization_id, occurred_at, data }`. The `id` is the
idempotency key (stable across retries and manual resends).

## Events

| Event | When | `data` |
|---|---|---|
| `creator.tracked` | A creator starts being tracked | `blogger_id`, `platform`, `channel_username` |
| `video.created` | A video is parsed and tracked | `video_id`, `blogger_id`, `external_video_id` |
| `stats.updated` | A video's aggregated stats change | `video_id`, `external_video_id`, `blogger_id` (always null) |
| `video.deleted` | A video stops being tracked | `video_id`, `blogger_id`, `external_video_id` |

One delivery per video, never a batch; no ordering guarantee. Key on
`video_id` — `external_video_id` can be rewritten.

## Verifying the signature

The secret is shown once when the endpoint is created. It is **base64**:
decode it to the 32 raw bytes that are the HMAC key.

```
signed_string = f"{ts}:{raw_body}"     # raw body exactly as received
h1            = HMAC-SHA256(base64_decode(secret), signed_string).hexdigest()
header        = f"ts={ts};h1={h1}"
```

Accept only if `ts` is digits, `h1` is 64 lowercase hex, `abs(now - ts) <= 300`,
and the HMAC matches in constant time. Verify against the **raw body** — a
parsed-and-re-serialized body changes bytes and never matches.

```js
import crypto from 'node:crypto'

export function verifyInfluticsDelivery({ secret, header, rawBody, now = Math.floor(Date.now() / 1000) }) {
  if (!header) return false
  const { ts, h1 } = Object.fromEntries(header.split(';').map((p) => p.split('=')))
  if (!/^\d+$/.test(ts ?? '') || !/^[0-9a-f]{64}$/.test(h1 ?? '')) return false
  if (Math.abs(now - Number(ts)) > 300) return false
  const key = Buffer.from(secret, 'base64')
  const expected = crypto.createHmac('sha256', key).update(`${ts}:${rawBody}`, 'utf8').digest('hex')
  return crypto.timingSafeEqual(Buffer.from(expected, 'hex'), Buffer.from(h1, 'hex'))
}
```

Rotating the secret keeps the old one valid for 24 hours: try both.

## Delivery semantics

- **Only an exact `200` counts as delivered** (`201`, `204` are failures);
  `410 Gone` drops the delivery permanently.
- Anything else is retried at most twice (~1 h then ~4 h), 3 attempts total.
- At-least-once: deduplicate on the delivery `id`; `stats.updated` can be
  coalesced (latest snapshot replaces queued ones).
- Answer within **10 seconds** with an empty body; acknowledge first, process
  afterwards.

## Setting up

Dashboard → Settings → Integrations → Webhooks: public HTTPS URL, tick events,
save, copy the secret, use **Send test ping**. History and manual resend live in
the same section.

## Rules

- Never log or echo the signing secret.
- Always verify the signature before trusting the payload.
- Never assume ordering or exactly-once delivery.
