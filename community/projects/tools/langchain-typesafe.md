# langchain-typesafe (LangChain's official TypeSafeClassifier: ask Jev Noul, Choice and Score questions from LangChain)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

LangChain partner package for TypeSafe. `TypeSafeClassifier` is a LangChain decision model (`BaseDecisionModel`) that sends a state and named Noul, Choice and Score questions to Jev and returns typed answers with probabilities, usable with `invoke` in chains and agents; an `experimental` extra adds helpers built on `langchain`. Maintained in the LangChain monorepo under `libs/partners/typesafe`, published on PyPI (0.1.0, 2026-11-11) and documented on LangChain's TypeSafe provider page.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/langchain-ai/langchain) |
| Maintainer | [LangChain (langchain-ai)](https://github.com/langchain-ai). Independently curated. |
| Format | Python package (`langchain-typesafe` on PyPI) |
| Requirements | Python 3.11+; `langchain-core` 1.8+; a TypeSafe API key in `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/langchain-ai/langchain/blob/1303ea9c99e56f190a65f1cae790a133cefa619f/libs/partners/typesafe/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`libs/partners/typesafe/langchain_typesafe/classifier.py`](https://github.com/langchain-ai/langchain/blob/1303ea9c99e56f190a65f1cae790a133cefa619f/libs/partners/typesafe/langchain_typesafe/classifier.py) at the pinned commit. |

## When to use

- LangChain apps that need routing, guards or scoring with calibrated probabilities inside a chain or agent.
- Mismatch: generating text; it only answers typed questions.

## How it works

`libs/partners/typesafe/langchain_typesafe/classifier.py` implements `TypeSafeClassifier` on top of the package's own HTTP client in `client.py`, which posts questions to TypeSafe's System One API; `types.py` defines the question and answer types. Integration evidence: [`libs/partners/typesafe/langchain_typesafe/classifier.py`](https://github.com/langchain-ai/langchain/blob/1303ea9c99e56f190a65f1cae790a133cefa619f/libs/partners/typesafe/langchain_typesafe/classifier.py).

## Get started

Add the package, set your key and invoke the classifier with a state and questions.

```sh
uv add langchain-typesafe
export TYPESAFE_API_KEY=...
# from langchain_typesafe import Choice, TypeSafeClassifier
# TypeSafeClassifier().invoke({"state": "...", "questions": {"department": Choice(...)}})
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- LangChain TypeSafe provider docs: [docs.langchain.com/oss/python/integrations/providers/typesafe](https://docs.langchain.com/oss/python/integrations/providers/typesafe)
- PyPI: [pypi.org/project/langchain-typesafe/](https://pypi.org/project/langchain-typesafe/)

## Limits and data handling

State and questions go to TypeSafe. Version 0.1.0; the API follows LangChain's decision-model interface.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 1303ea9c99e5](https://github.com/langchain-ai/langchain/tree/1303ea9c99e56f190a65f1cae790a133cefa619f/libs/partners/typesafe). Inspected `libs/partners/typesafe` (README, LICENSE, `classifier.py`, `client.py`) at the pinned monorepo commit and the `langchain-typesafe` 0.1.0 wheel from PyPI; nothing was run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
