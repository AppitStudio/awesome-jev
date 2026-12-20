# tidaltolabs-agent-llm

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Python multi-provider LLM routing layer for TidaltoLabs agents with a System One (`/v1/systemone`) structured-decision adapter among its provider adapters.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/TidaltoLabs/agent-llm) |
| Maintainer | [TidaltoLabs](https://github.com/TidaltoLabs). Independently curated. |
| Format | Python package (Apache-2.0; README in Chinese) |
| Requirements | Python and credentials for whichever providers you configure (a System One endpoint for Jev). |
| License | [Apache-2.0](https://github.com/TidaltoLabs/agent-llm/blob/368df8d7bb1618608d3c376d6d2f2391aebd04ba/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/tidaltolabs/agent_llm/adapters/systemone.py`](https://github.com/TidaltoLabs/agent-llm/blob/368df8d7bb1618608d3c376d6d2f2391aebd04ba/src/tidaltolabs/agent_llm/adapters/systemone.py) at the pinned commit. |

## When to use

- You want one routing and failover layer across OpenAI, Anthropic, Gemini and Chinese providers that also supports Jev decisions.
- You need a Python adapter that maps System One responses into a standard output.

## How it works

`LlmRouter` assembles requests per protocol; the `systemone` adapter posts typed decision requests to a System One-compatible endpoint and normalizes results beside chat, embedding and rerank adapters. Integration evidence: [`src/tidaltolabs/agent_llm/adapters/systemone.py`](https://github.com/TidaltoLabs/agent-llm/blob/368df8d7bb1618608d3c376d6d2f2391aebd04ba/src/tidaltolabs/agent_llm/adapters/systemone.py).

## Get started

Install the pinned package and configure provider slots in the router.

```sh
pip install "tidaltolabs-agent-llm==1.0.0"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/TidaltoLabs/agent-llm/blob/368df8d7bb1618608d3c376d6d2f2391aebd04ba/src/tidaltolabs/agent_llm/adapters/systemone.py](https://github.com/TidaltoLabs/agent-llm/blob/368df8d7bb1618608d3c376d6d2f2391aebd04ba/src/tidaltolabs/agent_llm/adapters/systemone.py)
- Project README: [github.com/TidaltoLabs/agent-llm/blob/368df8d7bb1618608d3c376d6d2f2391aebd04ba/README.md](https://github.com/TidaltoLabs/agent-llm/blob/368df8d7bb1618608d3c376d6d2f2391aebd04ba/README.md)

## Limits and data handling

Jev/System One is one adapter among many, not the whole project. README is in Chinese. Live calls go to whichever provider you configure.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 368df8d7bb16](https://github.com/TidaltoLabs/agent-llm/tree/368df8d7bb1618608d3c376d6d2f2391aebd04ba). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
