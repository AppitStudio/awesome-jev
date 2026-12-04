# x-herald by xartifact (self-hosted LLM gateway with a transparent JEV System One proxy)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Bun-based LLM gateway (README in English and Chinese) that proxies OpenAI, Anthropic and Responses traffic in its original protocol, with virtual keys, per-key rate limits, rule-based routing, failover with circuit breaking, logs, metrics and cost tracking. It also proxies Jev System One requests at `POST /api/v1/systemone`: the client's model name is routed to a configured TypeSafe instance and replaced before forwarding, so decision calls get the same keys, failover and logging as chat calls.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/xartifact/x-herald) |
| Maintainer | [xartifact](https://github.com/xartifact). Independently curated. |
| Format | Self-hosted gateway (Bun, Docker Compose) + web console |
| Requirements | Bun 1.3+ or Docker; a database per the compose files; your own TypeSafe API key for a JEV provider. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`apps/gateway/src/gateway/handlers/jev/system-one-handler.ts`](https://github.com/xartifact/x-herald/blob/7063e970ac8f0ee92910827d1622fc20975ce921/apps/gateway/src/gateway/handlers/jev/system-one-handler.ts) at the pinned commit. |

## When to use

- Teams already running a self-hosted LLM gateway who want Jev calls behind the same virtual keys, limits and logs.
- Mismatch: a single app calling Jev directly; the TypeSafe SDK is simpler.

## How it works

`apps/gateway/src/gateway/handlers/jev/system-one-handler.ts` forwards `/v1/systemone` requests to the selected provider instance (TypeSafe's `https://api.typesafe.ai`) through the shared failover executor. Integration evidence: [`apps/gateway/src/gateway/handlers/jev/system-one-handler.ts`](https://github.com/xartifact/x-herald/blob/7063e970ac8f0ee92910827d1622fc20975ce921/apps/gateway/src/gateway/handlers/jev/system-one-handler.ts).

## Get started

Run it with Docker Compose, then add a TypeSafe provider and an access model in the web console.

```sh
git clone https://github.com/xartifact/x-herald && cd x-herald
docker compose up -d
# add a TypeSafe provider (https://api.typesafe.ai) in the console, then send System One requests to /api/v1/systemone
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Quick start: [github.com/xartifact/x-herald/blob/main/QUICK-START.md](https://github.com/xartifact/x-herald/blob/main/QUICK-START.md)

## Limits and data handling

Requests pass through your gateway to TypeSafe; logging settings decide what is stored. The README shows an MIT badge, but the reviewed commit has no LICENSE file. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 7063e970ac8f](https://github.com/xartifact/x-herald/tree/7063e970ac8f0ee92910827d1622fc20975ce921). Inspected the README, licence status (no licence file) and `apps/gateway/src/gateway/handlers/jev/system-one-handler.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
