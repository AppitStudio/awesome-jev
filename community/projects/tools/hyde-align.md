# hyde-align by Shadi Buchanan (constraint-aware RAG study: Jev checks HyDE hypotheses and picks the evidence set)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Research project testing Jev at two points where a question-answering system can lose evidence: before retrieval, Jev checks whether HyDE's hypothetical passages keep the original question's details (Stage A); after retrieval, Jev picks source passages that together support an answer (Stage B). Evaluated on MuSiQue and QASPER against BM25, dense retrieval and rerankers. With a 3B Qwen reader, Jev's evidence selection gained 6.84 answer-F1 points over BGE on MuSiQue, while the QASPER difference was near zero. Includes a report-to-code guide and an offline replay of every chart.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Shadibuchanan/hyde-align) |
| Maintainer | [Shadi Buchanan (Shadibuchanan)](https://github.com/Shadibuchanan). Independently curated. |
| Format | Python research repo + report |
| Requirements | Python 3.11+; for live runs, a TypeSafe API key, plus llama.cpp and Qwen weights for the readers. Offline replay and tests need no key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/hyde_align/stage_a.py`](https://github.com/Shadibuchanan/hyde-align/blob/3ed7596b03147b12315dcbaf2b00f60c7eeccd75/src/hyde_align/stage_a.py) at the pinned commit. |

## When to use

- RAG builders weighing a decision model as a filter or evidence selector, with question-level results to inspect.
- Mismatch: a drop-in RAG library; this is an experiment harness tied to two benchmarks.

## How it works

`src/hyde_align/stage_a.py` posts each question and its hypotheses to `/v1/systemone` (default `jev-1.14.0`) with retries and timing; `experiments/decision-pipeline/pipeline.py` sends the Stage B subset-selection request and fallback. Integration evidence: [`src/hyde_align/stage_a.py`](https://github.com/Shadibuchanan/hyde-align/blob/3ed7596b03147b12315dcbaf2b00f60c7eeccd75/src/hyde_align/stage_a.py).

## Get started

Install with the test extra and replay the saved results without any API calls.

```sh
git clone https://github.com/Shadibuchanan/hyde-align && cd hyde-align
python -m venv .venv && .venv/bin/pip install ".[test]"
.venv/bin/pytest -q
# replay charts: see results/final/README.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Question-level scores: [github.com/Shadibuchanan/hyde-align/blob/main/results/final/confirmation.csv](https://github.com/Shadibuchanan/hyde-align/blob/main/results/final/confirmation.csv)
- Retrieval milestone: [github.com/Shadibuchanan/hyde-align/blob/main/docs/results.md](https://github.com/Shadibuchanan/hyde-align/blob/main/docs/results.md)

## Limits and data handling

Live runs send benchmark questions, hypotheses and candidate passages to TypeSafe. Results are on 60 development questions per benchmark and the README notes which parts used AI-generated code. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 3ed7596b0314](https://github.com/Shadibuchanan/hyde-align/tree/3ed7596b03147b12315dcbaf2b00f60c7eeccd75). Inspected the README, licence status (no licence file) and `src/hyde_align/stage_a.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
