# Jev Gateway by Fraktal DeFi DAO (container that lets several coding agents share one TypeSafe key over MCP or REST, with per-agent usage)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Podman or Docker container that sits in front of the TypeSafe API on `127.0.0.1:8787` so Hermes, Claude Code, Codex and other agents on one machine can call Jev at the same time. It exposes MCP tools (`jev_decide`, `jev_choice`, `jev_score`, `jev_noul`, `jev_models`, `jev_usage`) and a REST `/v1/systemone` pass-through, reads the key from a mounted secrets file rather than the image, and reports health and per-agent request and token usage. Distinct from the listed vinilana/jev-gateway.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/FraktalDeFiDAO/jev-gateway) |
| Maintainer | [Fraktal DeFi DAO](https://github.com/FraktalDeFiDAO). Independently curated. |
| Format | Python MCP + REST server packaged as a container (compose file included) |
| Requirements | Podman or Docker; a TypeSafe API key in a mounted env file. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_gateway/client.py`](https://github.com/FraktalDeFiDAO/jev-gateway/blob/1b831b536cb3eb2b787067dd19dbce40cb84f9a0/src/jev_gateway/client.py) at the pinned commit. |

## When to use

- Developers running several coding agents who want one shared Jev endpoint and one place to see usage.
- Mismatch: a hosted or multi-user service; it is meant for one machine and bills everything to one key.

## How it works

`src/jev_gateway/client.py` forwards each MCP or REST call to `/v1/systemone` on `https://api.typesafe.ai/v1` (default model `jev-latest`, configurable with `TYPESAFE_BASE_URL`), and the gateway records usage per calling agent. Integration evidence: [`src/jev_gateway/client.py`](https://github.com/FraktalDeFiDAO/jev-gateway/blob/1b831b536cb3eb2b787067dd19dbce40cb84f9a0/src/jev_gateway/client.py).

## Get started

Start the container, check health, then register it with your agents.

```sh
git clone https://github.com/FraktalDeFiDAO/jev-gateway && cd jev-gateway
JEV_KEY_FILE=/path/to/keys.env podman compose up -d --build
curl http://127.0.0.1:8787/health
./scripts/register-agents.sh
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Load and head-to-head tests: [github.com/FraktalDeFiDAO/jev-gateway/tree/main/tests](https://github.com/FraktalDeFiDAO/jev-gateway/tree/main/tests)

## Limits and data handling

All calls go to TypeSafe on the shared key. The README's quick start uses the author's own local paths, so adjust them. The MCP endpoint has no authentication beyond binding to localhost. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 1b831b536cb3](https://github.com/FraktalDeFiDAO/jev-gateway/tree/1b831b536cb3eb2b787067dd19dbce40cb84f9a0). Inspected the README, licence status (no licence file) and `src/jev_gateway/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
