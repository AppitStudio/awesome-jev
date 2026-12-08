# layajev-mcp by Roni Saguey (an MCP server that gives an agent probabilities over its own options and an act/escalate gate, using local Laya or remote Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An MCP server with a `decide` tool: give it a situation and candidate actions and it returns a probability for each option, the recommendation, its confidence and margin, and a gate of `act` or `escalate` when the leader is not confident enough (default 0.65) or barely ahead of the runner-up (default margin 0.15). It runs on Laya locally when that extra is installed, or on TypeSafe Jev remotely when a key is configured; the remote-only install has no dependencies. Distinct from the listed layajev (metalagman).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ronisaguey-ux/Laya-jev-mcp) |
| Maintainer | [Roni Saguey](https://github.com/ronisaguey-ux). Independently curated. |
| Format | MCP server (Python) |
| Requirements | Python 3.10+; for Jev a TypeSafe key (`TYPESAFE_API_KEY`) or an OpenRouter key; for local Laya, the `[laya]` extra (PyTorch and checkpoints). Not on PyPI as of 2026-12-09; install from Git. |
| License | [MIT](https://github.com/ronisaguey-ux/Laya-jev-mcp/blob/44fbe015b001646c6728222060abb2f714d4960d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`layajev/backends.py`](https://github.com/ronisaguey-ux/Laya-jev-mcp/blob/44fbe015b001646c6728222060abb2f714d4960d/layajev/backends.py) at the pinned commit. |

## When to use

- Agent builders who want a cheap numeric second opinion, and an explicit escalate path, when an agent has several plausible next actions.
- Mismatch: if you only want Jev, note that the server prefers local Laya when it is installed.

## How it works

`layajev/backends.py` defines `JevBackend`, which posts to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`) or OpenRouter's base URL, and `auto_backend()`, which prefers Laya when it is importable and Jev when it is configured. Integration evidence: [`layajev/backends.py`](https://github.com/ronisaguey-ux/Laya-jev-mcp/blob/44fbe015b001646c6728222060abb2f714d4960d/layajev/backends.py).

## Get started

Install from Git (remote Jev only), set your key, and register the server in your MCP client.

```sh
pip install "git+https://github.com/ronisaguey-ux/Laya-jev-mcp"
export TYPESAFE_API_KEY=...
# MCP client config: { "mcpServers": { "layajev": { "command": "layajev-mcp" } } }
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Tests: [github.com/ronisaguey-ux/Laya-jev-mcp/tree/44fbe015b001646c6728222060abb2f714d4960d/tests](https://github.com/ronisaguey-ux/Laya-jev-mcp/tree/44fbe015b001646c6728222060abb2f714d4960d/tests)
- Laya: [github.com/LeonaDavinci/laya-system-one](https://github.com/LeonaDavinci/laya-system-one)

## Limits and data handling

With the Jev backend the situation and options are sent to TypeSafe (or OpenRouter). If Laya is installed, `auto_backend()` uses it instead of Jev unless configured otherwise; the response's `backend` field shows which one answered. Thresholds are the maintainer's defaults.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 44fbe015b001](https://github.com/ronisaguey-ux/Laya-jev-mcp/tree/44fbe015b001646c6728222060abb2f714d4960d). Inspected the README, LICENSE and `layajev/backends.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
