# Qualixar Decision Layer

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Open-source plugin and local MCP server adding typed task, tool, skill, and review routing through TypeSafe Jev with local policy gates and auditable receipts.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/qualixar/decision-layer) |
| Maintainer | [qualixar](https://github.com/qualixar). Independently curated. |
| Format | Agent plugin and local MCP server (Python 3.11+, MIT) |
| Requirements | Python 3.11+ and Git (offline self-test needs no key); TypeSafe or OpenRouter key (or optional local Laya-MLX / Gemini Decision 2) for live routing. |
| License | [MIT](https://github.com/qualixar/decision-layer/blob/0136b572c533eb65ecec968e4601fb3df8329502/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugins/qualixar-jev-decision-layer/runtime/jev_auto/providers.py`](https://github.com/qualixar/decision-layer/blob/0136b572c533eb65ecec968e4601fb3df8329502/plugins/qualixar-jev-decision-layer/runtime/jev_auto/providers.py) at the pinned commit. |

## When to use

- Adding bounded Jev decision recipes, local policy checks, and audit receipts to Claude Code or Codex without giving the decision model execution authority.
- Testing decision gate contracts offline with synthetic fixtures before enabling live provider calls.

## How it works

The runtime in `plugins/qualixar-jev-decision-layer/runtime/jev_auto/providers.py` enforces fixed-destination transport to `https://api.typesafe.ai/v1/systemone` (`jev-1.13.0`) or `https://openrouter.ai/api/alpha/decisions` (`typesafe/jev-1.13`), with explicit local Laya-MLX and Gemini Decision 2 options documented in the README. Local policy gates validate every typed response and emit an auditable receipt while the host agent retains execution authority. Integration evidence: [`plugins/qualixar-jev-decision-layer/runtime/jev_auto/providers.py`](https://github.com/qualixar/decision-layer/blob/0136b572c533eb65ecec968e4601fb3df8329502/plugins/qualixar-jev-decision-layer/runtime/jev_auto/providers.py).

## Get started

Clone the repository and run the offline `qdecide selftest` to verify local gate contracts without an API key.

```sh
git clone https://github.com/qualixar/decision-layer.git
cd decision-layer
plugins/qualixar-jev-decision-layer/scripts/qdecide selftest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Product page: [qualixar.com/products/jev-decision-layer](https://qualixar.com/products/jev-decision-layer)
- Working with Jev guide: [github.com/qualixar/decision-layer/blob/0136b572c533eb65ecec968e4601fb3df8329502/docs/WORKING_WITH_JEV.md](https://github.com/qualixar/decision-layer/blob/0136b572c533eb65ecec968e4601fb3df8329502/docs/WORKING_WITH_JEV.md)
- Offline demo guide: [github.com/qualixar/decision-layer/blob/0136b572c533eb65ecec968e4601fb3df8329502/docs/DEMO.md](https://github.com/qualixar/decision-layer/blob/0136b572c533eb65ecec968e4601fb3df8329502/docs/DEMO.md)

## Limits and data handling

Supports optional non-TypeSafe providers (Gemini Decision 2, local Laya-MLX) in addition to TypeSafe Jev. Quick-start documentation targets macOS with Python 3.11+. Offline self-test and live routing were not run on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 0136b572c533](https://github.com/qualixar/decision-layer/tree/0136b572c533eb65ecec968e4601fb3df8329502). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
