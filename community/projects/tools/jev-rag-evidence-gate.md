# jev-rag-evidence-gate

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

RAG pipeline with a typed Jev (`noul`) evidence gate between hybrid retrieval and LLM generation, including injection checks and answerability abstention.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/crzyc0d3r/jev-rag-evidence-gate) |
| Maintainer | [crzyc0d3r](https://github.com/crzyc0d3r). Independently curated. |
| Format | Python RAG evidence-gate pipeline and evaluation harness (MIT) |
| Requirements | Python 3.10+ and `TYPESAFE_API_KEY` for live `JevJudge` calls (includes offline `LexicalJudge` and tests). |
| License | [MIT](https://github.com/crzyc0d3r/jev-rag-evidence-gate/blob/ff479db071d6894e3ae79093de244694c2e16871/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`rag_gate/judges.py`](https://github.com/crzyc0d3r/jev-rag-evidence-gate/blob/ff479db071d6894e3ae79093de244694c2e16871/rag_gate/judges.py) at the pinned commit. |

## When to use

- You want to filter retrieved RAG passages for actual evidence and prompt-injection attempts in one Jev request before calling a generator LLM.
- You want deterministic Python policy thresholds that abstain ('not in the documents') when retained passages cannot answer the query.

## How it works

Hybrid retrieval builds a candidate shortlist, `JevJudge` (`rag_gate/judges.py`) sends a packed `POST https://api.typesafe.ai/v1/systemone` request with per-passage `rel_<id>` and optional `inj_<id>` Noul questions plus an `answerable` check, and `rag_gate/policy.py` decides what reaches the generator LLM. Integration evidence: [`rag_gate/judges.py`](https://github.com/crzyc0d3r/jev-rag-evidence-gate/blob/ff479db071d6894e3ae79093de244694c2e16871/rag_gate/judges.py).

## Get started

Clone the repository, install dependencies, and run the test suite or evaluation pipeline.

```sh
git clone https://github.com/crzyc0d3r/jev-rag-evidence-gate.git
cd jev-rag-evidence-gate
pip install -e .
pytest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev Noul judge client and response validator: [github.com/crzyc0d3r/jev-rag-evidence-gate/blob/ff479db071d6894e3ae79093de244694c2e16871/rag_gate/judges.py](https://github.com/crzyc0d3r/jev-rag-evidence-gate/blob/ff479db071d6894e3ae79093de244694c2e16871/rag_gate/judges.py)
- Threshold and abstention policy: [github.com/crzyc0d3r/jev-rag-evidence-gate/blob/ff479db071d6894e3ae79093de244694c2e16871/rag_gate/policy.py](https://github.com/crzyc0d3r/jev-rag-evidence-gate/blob/ff479db071d6894e3ae79093de244694c2e16871/rag_gate/policy.py)

## Limits and data handling

Uses Jev strictly as the typed relevance/injection/answerability judge while a separate generator handles prose output. Sends queries and candidate passages to TypeSafe during live runs.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit ff479db071d6](https://github.com/crzyc0d3r/jev-rag-evidence-gate/tree/ff479db071d6894e3ae79093de244694c2e16871). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
