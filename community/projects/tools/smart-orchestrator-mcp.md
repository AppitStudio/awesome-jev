# Smart Orchestrator MCP by ketenci7enes (MCP server where Jev routes coding tasks to cheaper worker models and gates their diffs)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Turkish-documented MCP server for Antigravity that keeps raw files and long logs away from the main model: Jev classifies each task and routes it to free or cheap worker models (Muse Ember, DeepSeek, NVIDIA NIM, Gemini Flash fallbacks), then scores the produced diff against a quality threshold. It adds AST skeletons, Firecrawl research digests, silent test verification, a git-ship flow with secret scanning and a token dashboard.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ketenci7enes/smart-orchestrator-mcp) |
| Maintainer | [ketenci7enes](https://github.com/ketenci7enes). Independently curated. |
| Format | Python MCP server |
| Requirements | Python; `OPENROUTER_API_KEY` (Jev runs on OpenRouter), plus `EVREN_API_KEY` and `FIRECRAWL_API_KEY` for workers and research. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`orchestrator/jev_client.py`](https://github.com/ketenci7enes/smart-orchestrator-mcp/blob/7f4c69c8d55d99b3aaa8ed4942c8f1e48804b33d/orchestrator/jev_client.py) at the pinned commit. |

## When to use

- Agent users who want routing and diff checks done by a cheap decision model before a large model sees anything.
- Mismatch: a single-provider setup; it depends on several third-party model and search services.

## How it works

`orchestrator/jev_client.py` calls OpenRouter's `/api/alpha/decisions` endpoint with `typesafe/jev-latest` (dated 1.13/1.14 pins and `typesafe/jev-router` configurable) for routing and the diff quality gate; workers run behind it. Integration evidence: [`orchestrator/jev_client.py`](https://github.com/ketenci7enes/smart-orchestrator-mcp/blob/7f4c69c8d55d99b3aaa8ed4942c8f1e48804b33d/orchestrator/jev_client.py).

## Get started

Copy `.env.example` to `.env`, add keys, and register the server in Antigravity.

```sh
git clone https://github.com/ketenci7enes/smart-orchestrator-mcp.git
cd smart-orchestrator-mcp && cp .env.example .env
python server.py   # stdio MCP server
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (Turkish): [github.com/ketenci7enes/smart-orchestrator-mcp/blob/7f4c69c8d55d99b3aaa8ed4942c8f1e48804b33d/README.md](https://github.com/ketenci7enes/smart-orchestrator-mcp/blob/7f4c69c8d55d99b3aaa8ed4942c8f1e48804b33d/README.md)
- Configuration: [github.com/ketenci7enes/smart-orchestrator-mcp/blob/7f4c69c8d55d99b3aaa8ed4942c8f1e48804b33d/orchestrator/config.py](https://github.com/ketenci7enes/smart-orchestrator-mcp/blob/7f4c69c8d55d99b3aaa8ed4942c8f1e48804b33d/orchestrator/config.py)

## Limits and data handling

Task descriptions and diffs go to OpenRouter (Jev and worker models), other worker providers and Firecrawl. No LICENSE file on the reviewed commit. Savings figures in the README are the author's own measurements. Created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 7f4c69c8d55d](https://github.com/ketenci7enes/smart-orchestrator-mcp/tree/7f4c69c8d55d99b3aaa8ed4942c8f1e48804b33d). Inspected the README, LICENSE status and `orchestrator/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
