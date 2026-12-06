# jev-skill-router by ydmw74 (a stdio MCP server for Hermes Agent that suggests at most one skill per request using TypeSafe's skill-suggestion cookbook pattern)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Python MCP server for Hermes Agent with one tool, `skill_select`. Hermes cuts each skill's index description to about 60 characters, so with 190+ skills the agent often loads the wrong one or loads one it does not need. This server asks Jev twice: first a choice over every skill name plus three yes/no gates on whether the turn needs a skill at all, then a rerank of the top three with their full descriptions. It returns one skill name or an abstain in a block placed after the roster, so prompt caching still works. The README cites TypeSafe's cookbook numbers on the Hermes catalog (wrong loads 16.8% to 7.3%).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ydmw74/jev-skill-router) |
| Maintainer | [ydmw74](https://github.com/ydmw74). Independently curated. |
| Format | Python stdio MCP server (Hermes plugin), managed with uv |
| Requirements | Python 3.10+, uv, Hermes Agent and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_skill_router/mcp_server.py`](https://github.com/ydmw74/jev-skill-router/blob/d03381c953088359706d965980cf0a31a4de4101/src/jev_skill_router/mcp_server.py) at the pinned commit. |

## When to use

- Hermes users with large skill rosters who see wrong or needless skill loads.
- Mismatch: agents with a handful of skills, where the extra two Jev calls per request add little.

## How it works

`src/jev_skill_router/mcp_server.py` loads the skill roster from `$HERMES_HOME/skills`, sends a choice question over all skill names plus `noul` gates to `https://api.typesafe.ai/v1/systemone`, abstains when the gate mean is under 0.30, then sends a second request reranking the top three with one `fits` noul each. Integration evidence: [`src/jev_skill_router/mcp_server.py`](https://github.com/ydmw74/jev-skill-router/blob/d03381c953088359706d965980cf0a31a4de4101/src/jev_skill_router/mcp_server.py).

## Get started

Clone and sync the project, then register it under `mcp_servers` in your Hermes config with your TypeSafe key.

```sh
git clone https://github.com/ydmw74/jev-skill-router.git && cd jev-skill-router
uv sync
# then add to ~/.hermes/config.yaml under mcp_servers:
#   jev-skill-router: {command: uv, args: [run, --project, <path>, jev-skill-router, mcp], env: {JEV_TYPESAFE_API_KEY: <your-key>}}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Request body tests: [github.com/ydmw74/jev-skill-router/blob/d03381c953088359706d965980cf0a31a4de4101/tests/test_request_body.py](https://github.com/ydmw74/jev-skill-router/blob/d03381c953088359706d965980cf0a31a4de4101/tests/test_request_body.py)
- Hermes plugin manifest: [github.com/ydmw74/jev-skill-router/blob/d03381c953088359706d965980cf0a31a4de4101/plugin.json](https://github.com/ydmw74/jev-skill-router/blob/d03381c953088359706d965980cf0a31a4de4101/plugin.json)

## Limits and data handling

Each request plus skill names and descriptions go to TypeSafe with your key. The accuracy figures quoted are TypeSafe's cookbook results, not a test of this repository. No licence file, so reuse rights are not granted; code comments are partly in German.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit d03381c95308](https://github.com/ydmw74/jev-skill-router/tree/d03381c953088359706d965980cf0a31a4de4101). Inspected the README, the repository root (no licence file) and `src/jev_skill_router/mcp_server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
