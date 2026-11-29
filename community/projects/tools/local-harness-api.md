# local-harness-api by kongpop10 (OpenAI-compatible verification gateway for local Ignis models; System One decisions locally, hosted Jev on overflow)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Gateway that sits in front of a local Ignis inference server and exposes a drop-in `/v1/chat/completions` endpoint with adaptive verification: routing, passage filtering, unsafe-code gating and answer audits use Ignis's own `/v1/systemone` decision endpoint, escalating to hosted TypeSafe Jev when local decode lanes are full or an answer falls in an uncertainty band. Also includes a constraint compiler, a bubblewrap sandbox for model-written verification scripts and key-free retrieval.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kongpop10/local-harness-api) |
| Maintainer | [kongpop10](https://github.com/kongpop10). Independently curated. |
| Format | Python server (FastAPI) |
| Requirements | Linux, a running Ignis server, Python and uv; a TypeSafe key only for hosted Jev escalation. |
| License | [MIT](https://github.com/kongpop10/local-harness-api/blob/c7d28a0d97f4155fa8373d36a043a6350d00ff6b/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/harness/decisions.py`](https://github.com/kongpop10/local-harness-api/blob/c7d28a0d97f4155fa8373d36a043a6350d00ff6b/src/harness/decisions.py) at the pinned commit. |

## When to use

- People running local models who want a decision plane and hosted Jev as a fallback.
- Mismatch: hosted-only setups; it is built around a local Ignis server.

## How it works

`src/harness/decisions.py` sends System One requests to the local Ignis server and, on overflow or uncertainty, to `https://api.typesafe.ai/v1/systemone` (Jev). Integration evidence: [`src/harness/decisions.py`](https://github.com/kongpop10/local-harness-api/blob/c7d28a0d97f4155fa8373d36a043a6350d00ff6b/src/harness/decisions.py).

## Get started

Install with uv and start the server next to your Ignis instance.

```sh
git clone https://github.com/kongpop10/local-harness-api && cd local-harness-api
uv sync
uv run python -m harness.server
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks: [github.com/kongpop10/local-harness-api/tree/main/benchmarks](https://github.com/kongpop10/local-harness-api/tree/main/benchmarks)

## Limits and data handling

Only escalated requests go to TypeSafe. Benchmarks are the author's own. Created 2026-11-28; early project.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit c7d28a0d97f4](https://github.com/kongpop10/local-harness-api/tree/c7d28a0d97f4155fa8373d36a043a6350d00ff6b). Inspected the README, LICENSE and `src/harness/decisions.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
