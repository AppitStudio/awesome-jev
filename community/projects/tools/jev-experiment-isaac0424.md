# Jev(TypeSafe) 학습 프로젝트 by Isaac0424 (Korean-language Jev tutorial with runnable Python examples: routing, RAG gate, token economics)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Korean-language walkthrough of using Jev in practice: request structure, the three primitive types, reading answers, batching questions, handling uncertainty, and Korean-specific limits. Runnable Python examples cover a first call, an intent router, a RAG gate and token economics; the author says every number in the text comes from running the code.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Isaac0424/Jev_experiment) |
| Maintainer | [Isaac0424](https://github.com/Isaac0424). Independently curated. |
| Format | Python tutorial (uv project, Korean README) |
| Requirements | Python with uv; the official `typesafe_sdk`; `TYPESAFE_API_KEY`. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_experiment/router.py`](https://github.com/Isaac0424/Jev_experiment/blob/142e8c8b53904c6014b4f3d256a98d2207c55915/src/jev_experiment/router.py) at the pinned commit. |

## When to use

- Korean-speaking developers learning Jev from first principles.
- Mismatch: non-Korean readers; the prose is Korean only.

## How it works

The README is read in order with `ex1.py` and `router.py`; `router.py` uses `TypeSafeClient` from the official SDK to route requests with typed questions, and `rag_gate.py` decides whether retrieval is needed. Integration evidence: [`src/jev_experiment/router.py`](https://github.com/Isaac0424/Jev_experiment/blob/142e8c8b53904c6014b4f3d256a98d2207c55915/src/jev_experiment/router.py).

## Get started

Clone the repo, set your key, and run the examples in the README's order.

```sh
git clone https://github.com/Isaac0424/Jev_experiment && cd Jev_experiment
uv sync
export TYPESAFE_API_KEY=...
uv run python src/jev_experiment/ex1.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Router example: [github.com/Isaac0424/Jev_experiment/blob/142e8c8b53904c6014b4f3d256a98d2207c55915/src/jev_experiment/router.py](https://github.com/Isaac0424/Jev_experiment/blob/142e8c8b53904c6014b4f3d256a98d2207c55915/src/jev_experiment/router.py)
- RAG gate: [github.com/Isaac0424/Jev_experiment/blob/142e8c8b53904c6014b4f3d256a98d2207c55915/src/jev_experiment/rag_gate.py](https://github.com/Isaac0424/Jev_experiment/blob/142e8c8b53904c6014b4f3d256a98d2207c55915/src/jev_experiment/rag_gate.py)

## Limits and data handling

No LICENSE file, so no reuse rights are granted. Learning project; examples make live TypeSafe calls billed to your key. Measurements in the text are the author's.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 142e8c8b5390](https://github.com/Isaac0424/Jev_experiment/tree/142e8c8b53904c6014b4f3d256a98d2207c55915). Read the README section outline and inspected `src/jev_experiment/` at the pinned commit; nothing was run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
