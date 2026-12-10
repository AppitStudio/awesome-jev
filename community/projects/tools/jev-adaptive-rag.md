# Jev adaptive RAG by Ivan (ichichikin) (can a decision model tune RAG retrieval per question? Jev zero-shot vs a fine-tuned open model vs plain regression)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A pre-registered study and animated demo on choosing retrieval settings per question: BM25/vector balance, latest vs historical records, document type, source and whether to use HyDE. On 448 held-out questions from 16 unseen product families (synthetic benchmark, nDCG@5), Jev 1.14 zero-shot reached 0.685 (+40% over fixed weights) from text descriptions alone, behind hand-written rules (0.730), Kev 0.8B + LoRA (0.741) and a plain ridge regression (0.784); the Jev holdout run cost about $0.04. Includes frozen request/response pairs and an offline replay.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ichichikin/jev-adaptive-rag) |
| Maintainer | [Ivan (ichichikin)](https://github.com/ichichikin). Independently curated. |
| Format | Python experiment + saved results + single-file HTML demo |
| Requirements | Python with NumPy to replay or verify results offline; a TypeSafe key only to re-call Jev. |
| License | [MIT (code); CC BY 4.0 (data and results)](https://github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`experiment/demo-v1/jev-zero-shot/study.py`](https://github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/experiment/demo-v1/jev-zero-shot/study.py) at the pinned commit. |

## When to use

- RAG builders deciding whether to let a decision model pick retrieval settings per query, and how that compares with training a small selector.
- Mismatch: production evidence; the corpus and questions are synthetic and the metric covers retrieval only.

## How it works

`experiment/demo-v1/jev-zero-shot/study.py` makes two calls per query to `https://api.typesafe.ai/v1/systemone` (model `jev-1.14.0`): one chooses the BM25 share and the time, document-type and source preferences, the second decides HyDE; `replay.py` re-scores the saved answers offline. Integration evidence: [`experiment/demo-v1/jev-zero-shot/study.py`](https://github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/experiment/demo-v1/jev-zero-shot/study.py).

## Get started

Clone and verify the headline numbers or replay the Jev holdout offline.

```sh
git clone https://github.com/ichichikin/jev-adaptive-rag && cd jev-adaptive-rag
pip install numpy
python experiment/verify_results.py
python experiment/demo-v1/jev-zero-shot/replay.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (results, plot twist, demo): [github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/README.md](https://github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/README.md)
- Jev zero-shot write-up: [github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/experiment/demo-v1/jev-zero-shot/README.md](https://github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/experiment/demo-v1/jev-zero-shot/README.md)
- All results: [github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/experiment/RESULTS.md](https://github.com/ichichikin/jev-adaptive-rag/blob/3fe24a123aa3066ecfc076d557a22fdb9a05ae69/experiment/RESULTS.md)

## Limits and data handling

Synthetic benchmark; Jev was evaluated after the pre-registered main study on the same frozen holdout. Hosted models can change under the same name. Some labels are kept private.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 3fe24a123aa3](https://github.com/ichichikin/jev-adaptive-rag/tree/3fe24a123aa3066ecfc076d557a22fdb9a05ae69). Inspected the README, LICENSE and LICENSE-DATA.md and `experiment/demo-v1/jev-zero-shot/study.py` at the pinned commit; the study was not rerun on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
