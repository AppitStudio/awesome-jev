# decisions-mcp by Daniel Munoz (MCP server giving Claude Code a cheap `decide` tool backed by TypeSafe Jev or the OpenAI Decisions API)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

MCP server (on PyPI) that gives Claude Code a `decide` tool for quick decisions that need no text: picking the next workflow state from known transitions, estimating how likely a claim is, or rating on a scale. It calls a decision-model API, either TypeSafe Jev (native or via OpenRouter) or any OpenAI `/v1/decisions`-compatible gateway, with no default URL and no fallback to another provider. Not the same project as GorOhanyan/decisions-mcp, which is listed separately.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/daniel-munoz/decisions-mcp) |
| Maintainer | [Daniel Munoz](https://github.com/daniel-munoz). Independently curated. |
| Format | Python MCP server (PyPI `decisions-mcp`, run with uvx) |
| Requirements | uv (Python 3.11+) and a TypeSafe, OpenRouter or OpenAI-compatible decisions key. |
| License | [MIT](https://github.com/daniel-munoz/decisions-mcp/blob/f38400736d93ecd77fd82726b523874ccc1d5a00/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/decisions_mcp/providers/jev.py`](https://github.com/daniel-munoz/decisions-mcp/blob/f38400736d93ecd77fd82726b523874ccc1d5a00/src/decisions_mcp/providers/jev.py) at the pinned commit. |

## When to use

- Claude Code users who want small decisions offloaded to a cheaper, faster typed model.
- Mismatch: tasks that need generated text.

## How it works

`src/decisions_mcp/providers/jev.py` posts the tool's state and typed questions to `https://api.typesafe.ai/v1/systemone` (or OpenRouter's decisions endpoint) and returns the typed answers with probabilities to the agent. Integration evidence: [`src/decisions_mcp/providers/jev.py`](https://github.com/daniel-munoz/decisions-mcp/blob/f38400736d93ecd77fd82726b523874ccc1d5a00/src/decisions_mcp/providers/jev.py).

## Get started

Register the server with Claude Code using the Jev provider and your key.

```sh
claude mcp add decisions --scope user \
  -e DECISIONS_PROVIDER=jev \
  -e DECISIONS_BASE_URL=https://api.typesafe.ai/v1/systemone \
  -e DECISIONS_API_KEY="$TYPESAFE_API_KEY" \
  -- uvx decisions-mcp
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- PyPI: [pypi.org/project/decisions-mcp/](https://pypi.org/project/decisions-mcp/)

## Limits and data handling

Evidence and questions go only to the base URL you configure; the server does not log them.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit f38400736d93](https://github.com/daniel-munoz/decisions-mcp/tree/f38400736d93ecd77fd82726b523874ccc1d5a00). Inspected the README, LICENSE and `src/decisions_mcp/providers/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
