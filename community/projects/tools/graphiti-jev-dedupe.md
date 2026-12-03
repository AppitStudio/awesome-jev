# Graphiti JevClient (Zep's knowledge-graph library can route node dedupe and edge contradiction checks to Jev)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Graphiti, Zep's open-source library for temporal knowledge graphs for agents, includes a `JevClient` that sends only the entity-dedupe and edge-resolution prompts to Jev while a general LLM keeps extraction and summaries. Jev decides whether two nodes are the same entity and whether a new fact contradicts an old one, which drives Graphiti's fact invalidation. An example runs four episodes on FalkorDB, showing a name variant, a repeated fact and a change of responsibility.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/getzep/graphiti) |
| Maintainer | [Zep (getzep)](https://github.com/getzep). Independently curated. |
| Format | Python library feature (graphiti-core) |
| Requirements | Python 3.11+; a graph database (FalkorDB in the example); an OpenAI key for extraction; a TypeSafe key (`JEV_API_KEY`). |
| License | [Apache-2.0](https://github.com/getzep/graphiti/blob/736cc2a1bf96a375242c94d2642b5ecb1b1fe1e2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/GitTrend0x/status/2128482035522064806)). |
| Jev evidence | [`graphiti_core/llm_client/jev_client.py`](https://github.com/getzep/graphiti/blob/736cc2a1bf96a375242c94d2642b5ecb1b1fe1e2/graphiti_core/llm_client/jev_client.py) at the pinned commit. |

## When to use

- Graphiti users who want cheaper, probability-scored dedupe and contradiction checks.
- Mismatch: extraction or summaries; the example's README says to keep those on a general LLM.

## How it works

`graphiti_core/llm_client/jev_client.py` turns `dedupe_nodes.nodes` and `dedupe_edges.resolve_edge` prompts into System One questions and calls TypeSafe; `examples/jev/jev_dedupe_falkordb.py` wires it in next to the OpenAI client. Added in #1984 (October 2026); an OpenAI Decisions client is provided alongside. Integration evidence: [`graphiti_core/llm_client/jev_client.py`](https://github.com/getzep/graphiti/blob/736cc2a1bf96a375242c94d2642b5ecb1b1fe1e2/graphiti_core/llm_client/jev_client.py).

## Get started

Start FalkorDB, set both keys and run the example from the repo.

```sh
git clone https://github.com/getzep/graphiti && cd graphiti
uv sync --extra dev
docker run -p 6379:6379 falkordb/falkordb:latest
cd examples/jev && cp .env.example .env   # OPENAI_API_KEY, JEV_API_KEY
uv run python jev_dedupe_falkordb.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev example: [github.com/getzep/graphiti/tree/main/examples/jev](https://github.com/getzep/graphiti/tree/main/examples/jev)
- Design spec: [github.com/getzep/graphiti/blob/main/spec/jev-decision-client.md](https://github.com/getzep/graphiti/blob/main/spec/jev-decision-client.md)

## Limits and data handling

Dedupe prompt content (entity and fact text) goes to TypeSafe. Results depend on what the extraction model writes, as the example's README explains.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 736cc2a1bf96](https://github.com/getzep/graphiti/tree/736cc2a1bf96a375242c94d2642b5ecb1b1fe1e2). Inspected the README, LICENSE, `graphiti_core/llm_client/jev_client.py`, `examples/jev/` and `spec/jev-decision-client.md` in a sparse checkout at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
