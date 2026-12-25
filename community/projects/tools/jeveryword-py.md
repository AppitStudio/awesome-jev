# jeveryword (Python)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Provider-agnostic Python port of jeveryword that extracts exact text spans and classifies chunks by asking a choice-based decision model such as TypeSafe Jev to pick token IDs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/syedmuazzam/jeveryword-py) |
| Maintainer | [syedmuazzam](https://github.com/syedmuazzam). Independently curated. |
| Format | Python library (MIT) |
| Requirements | Python 3.12+; optional `litellm` or `httpx` extras; a decision-model key such as `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jeveryword/adapters/http.py`](https://github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/src/jeveryword/adapters/http.py) at the pinned commit. |

## When to use

- You need exact substrings (cities, weights, prices) pulled from text without free-form generation.
- You want extraction that returns offsets you can verify against the source text.

## How it works

jeveryword numbers every token in the source text and offers token IDs or ID ranges as multiple-choice options to a decisions model. The chosen IDs map back to exact spans, so `text[start:end]` equals the extracted value. Adapters call LiteLLM's System One interface or a direct HTTP endpoint; the HTTP adapter defaults to `https://api.typesafe.ai/v1` with `jev-1.14.0`. Integration evidence: [`src/jeveryword/adapters/http.py`](https://github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/src/jeveryword/adapters/http.py).

## Get started

```bash
uv add "jeveryword[http] @ git+https://github.com/syedmuazzam/jeveryword-py.git"
```

See the README quick start for `extract_spans` with the LiteLLM evaluator. Live extraction sends the source text to the chosen provider. Not run on the review host.

## Examples and demos

- HTTP adapter: [github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/src/jeveryword/adapters/http.py](https://github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/src/jeveryword/adapters/http.py)
- LiteLLM adapter: [github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/src/jeveryword/adapters/litellm.py](https://github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/src/jeveryword/adapters/litellm.py)
- Project README: [github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/README.md](https://github.com/syedmuazzam/jeveryword-py/blob/a58f69821348311b1061925ab67bd7d1b8d311ea/README.md)

## Limits and data handling

Works with any choice-based decisions model, so Jev is one supported backend. Extraction quality depends on tokenization and the model's choices; no benchmarks were checked on the review host.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit a58f69821348](https://github.com/syedmuazzam/jeveryword-py/tree/a58f69821348311b1061925ab67bd7d1b8d311ea). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
