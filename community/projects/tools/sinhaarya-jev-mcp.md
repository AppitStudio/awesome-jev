# jev-mcp by Arya Sinha (a single-file MCP server that gives Claude Code validated Jev choice questions and research-paper screening)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A one-file Python MCP server (about 330 lines, FastMCP over stdio) with three tools: `jev_status` (key and model check, not billed), `jev_decide` (up to 20 closed-form choice questions about JSON material, returning label, confidence and probabilities) and `jev_screen_papers` (ranks up to 25 papers from paper-search or arXiv MCP servers by relevance, contribution type and reading priority). Every response is checked for model version, question IDs, allowed labels and probabilities that sum to 1 before it is returned.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sinhaarya04/jev-mcp) |
| Maintainer | [sinhaarya04](https://github.com/sinhaarya04). Independently curated. |
| Format | Python MCP server (stdio, PEP 723 script) |
| Requirements | Python 3.11+ (or `uv`), an MCP client such as Claude Code, and a TypeSafe key (`TYPESAFE_API_KEY` or `JEV_ENV_FILE`; default model `jev-1.13.0`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_mcp.py`](https://github.com/sinhaarya04/jev-mcp/blob/d927baa472bb2fc4b6b079b742217873e9bca28c/jev_mcp.py) at the pinned commit. |

## When to use

- Agents that need typed, checked Jev decisions or a quick ranked reading list from paper-search results inside Claude Code.
- Mismatch: free-text summaries or more than 25 papers per call.

## How it works

`jev_mcp.py` posts to `POST https://api.typesafe.ai/v1/systemone`, validates the typed answers and retries a malformed response once; paper text is passed as untrusted material with an instruction to ignore instructions inside it. Integration evidence: [`jev_mcp.py`](https://github.com/sinhaarya04/jev-mcp/blob/d927baa472bb2fc4b6b079b742217873e9bca28c/jev_mcp.py).

## Get started

Register the script with your MCP client and point it at your key.

```sh
git clone https://github.com/sinhaarya04/jev-mcp
claude mcp add jev -s user -e JEV_ENV_FILE=/path/to/.env -- uv run --script /path/to/jev-mcp/jev_mcp.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (tools, config, install): [github.com/sinhaarya04/jev-mcp/blob/d927baa472bb2fc4b6b079b742217873e9bca28c/README.md](https://github.com/sinhaarya04/jev-mcp/blob/d927baa472bb2fc4b6b079b742217873e9bca28c/README.md)
- Offline tests: [github.com/sinhaarya04/jev-mcp/blob/d927baa472bb2fc4b6b079b742217873e9bca28c/test_jev_mcp.py](https://github.com/sinhaarya04/jev-mcp/blob/d927baa472bb2fc4b6b079b742217873e9bca28c/test_jev_mcp.py)

## Limits and data handling

JSON material and paper metadata go to TypeSafe; each decide call and each screened paper is billed. The key is never logged or returned by a tool. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit d927baa472bb](https://github.com/sinhaarya04/jev-mcp/tree/d927baa472bb2fc4b6b079b742217873e9bca28c). Inspected the README, the repository root (no licence file) and `jev_mcp.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
