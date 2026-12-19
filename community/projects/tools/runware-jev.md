# Runware (Jev Compatible API)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Commercial AI inference platform hosting TypeSafe Jev 1.13, 1.14, and 1.16 (`typesafe:jev@1.16`) on a TypeSafe-compatible `POST /v1/decisions` endpoint.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://runware.ai/docs/models/typesafe-jev-1-16) |
| Maintainer | [Runware, Inc.](https://runware.ai/) (`@runware`). Independently curated. |
| Format | Commercial TypeSafe-compatible hosted decisions API (`POST /v1/decisions`) |
| Requirements | Runware account and `RUNWARE_API_KEY`; works with official `typesafe_sdk` / `@typesafe-ai/sdk` by changing `base_url` to `https://api.runware.ai`. |
| License | Commercial hosted API (proprietary, © 2026 Runware, Inc.) on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Commercial hosted inference provider; closed source. Check current Runware pricing. Live inference was not run on the review host. Discovered via X ([post](https://x.com/runware/status/2133995949236134122)). |
| Jev evidence | [`models/typesafe-jev-1-16`](https://runware.ai/docs/models/typesafe-jev-1-16) at the pinned release. |

## When to use

- You want to call TypeSafe Jev 1.16 (`typesafe:jev@1.16`), Jev 1.14, or Jev 1.13 through Runware billing using the official TypeSafe Python or TypeScript SDK.
- You want a drop-in base URL swap (`https://api.runware.ai`) that preserves TypeSafe's `choice`, `score`, and `noul` request and response schema.

## How it works

Runware exposes a TypeSafe-compatible `POST https://api.runware.ai/v1/decisions` endpoint (`models/typesafe-jev-1-16`) so existing `TypeSafeClient` code works by swapping `base_url` and `api_key` and passing explicit model IDs (`typesafe:jev@1.16`, `typesafe:jev@1.14`, `typesafe:jev@1`). Integration evidence: [`models/typesafe-jev-1-16`](https://runware.ai/docs/models/typesafe-jev-1-16).

## Get started

Create a Runware API key, point `TypeSafeClient` at `https://api.runware.ai`, and pass `model="typesafe:jev@1.16"` on every request.

```sh
curl -X POST https://api.runware.ai/v1/decisions \
  -H "Authorization: Bearer $RUNWARE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"typesafe:jev@1.16","state":"I was charged twice.","questions":{"category":{"type":"choice","instructions":"What is this ticket about?","criteria":{"billing":null,"technical":null,"other":null}}}}'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev 1.16 API docs and pricing: [runware.ai/docs/models/typesafe-jev-1-16](https://runware.ai/docs/models/typesafe-jev-1-16)
- Runware compatible APIs reference: [runware.ai/docs/tools/compatible-apis](https://runware.ai/docs/tools/compatible-apis)

## Limits and data handling

Commercial closed-source hosted API. Pricing documented at $0.021 per 1M input tokens through 2026-12-31 ($0.042 standard thereafter) as checked 2026-12-19; check current Runware pricing before production use. Live API calls were not run on the review host.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [live docs 2026-12-19](https://runware.ai/docs/tools/compatible-apis). Read Runware Jev 1.16 docs (runware.ai/docs/models/typesafe-jev-1-16), compatible APIs docs, and X announcement; live API calls were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
