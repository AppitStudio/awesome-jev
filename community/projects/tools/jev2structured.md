# jev2structured by Chris Kilner (runs code written for the `jev` Python library against any OpenAI-compatible model with structured outputs; does not call Jev)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Drop-in client for the `jev` Python library: the same `@fn` functions, Pydantic models and `decide` calls, but the questions jev compiles become a strict JSON schema sent as `response_format` to any OpenAI-compatible endpoint (OpenAI, vLLM, llama.cpp, Ollama, LM Studio), and the reply is validated back into your typed model. Can also be passed to jev itself as a client, and ships a CLI and a small server plus JevBench and throughput scripts. Answers come from whatever model you point it at, not from Jev. Independent of TypeSafe.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rhiza-fr/jev2structured) |
| Maintainer | [Chris Kilner](https://github.com/rhiza-fr). Independently curated. |
| Format | Python 3.14 library, CLI and server |
| Requirements | Python 3.14; an OpenAI-compatible endpoint with structured outputs (hosted key or a local server). |
| License | [MIT](https://github.com/rhiza-fr/jev2structured/blob/2a417b6734034e588beea1825b6e59340fcf6112/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev2structured/_client.py`](https://github.com/rhiza-fr/jev2structured/blob/2a417b6734034e588beea1825b6e59340fcf6112/src/jev2structured/_client.py) at the pinned commit. |

## When to use

- Developers with jev code who want to try local or other hosted models without rewriting it.
- Mismatch: using Jev itself; answers and calibration will differ.

## How it works

`src/jev2structured/_client.py` subclasses the TypeSafe client so jev's `system_one` call is answered by a structured-output chat completion and returned as a `SystemOneResponse`. Integration evidence: [`src/jev2structured/_client.py`](https://github.com/rhiza-fr/jev2structured/blob/2a417b6734034e588beea1825b6e59340fcf6112/src/jev2structured/_client.py).

## Get started

Install from GitHub, point it at a model, and decorate a function as with jev.

```sh
pip install git+https://github.com/rhiza-fr/jev2structured
export JEV2STRUCTURED_MODEL=gpt-4.1-mini OPENAI_API_KEY=...
# or OPENAI_BASE_URL=http://localhost:11434/v1 for Ollama
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmarks: [github.com/rhiza-fr/jev2structured/tree/main/bench](https://github.com/rhiza-fr/jev2structured/tree/main/bench)

## Limits and data handling

Data goes to whichever endpoint you configure. Not on PyPI (v0.1.0).

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 2a417b673403](https://github.com/rhiza-fr/jev2structured/tree/2a417b6734034e588beea1825b6e59340fcf6112). Inspected the README, LICENSE and `src/jev2structured/_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
