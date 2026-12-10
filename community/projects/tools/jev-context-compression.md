# Small Decision Models for Context Compression by tbn5pj (a CS6501 study where Jev picks which HotpotQA paragraphs a 7B model gets to read)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A course project (CS6501 AI Systems) on query-aware context compression: Jev scores each candidate paragraph for a HotpotQA question, a greedy selector keeps whole paragraphs within a token budget, and Qwen2.5-7B-Instruct answers from what is kept. On 160 held-out questions at about 4× compression, Jev Relevance reached answer F1 0.520 against 0.423 for full context, 0.370 for BM25 and 0.357 for LongLLMLingua, but took longer end to end (0.61 s versus 0.31 s for full context).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tbn5pj/jev-context-compression) |
| Maintainer | [tbn5pj](https://github.com/tbn5pj). Independently curated. |
| Format | Python research code, saved results, figures and demo |
| Requirements | Linux, Python 3.10 or 3.11; a BF16 CUDA GPU for full reruns; a TypeSafe key only for fresh Jev requests (the replay and demo use saved data). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_client.py`](https://github.com/tbn5pj/jev-context-compression/blob/4807ff1f64697a3b7cbe1a8dd2000e0de61f3bd8/src/jev_client.py) at the pinned commit. |

## When to use

- RAG and agent builders weighing a decision model as a paragraph selector before a small LLM.
- Mismatch: latency-critical paths; in this study Jev selection took longer end to end than sending the full context.

## How it works

`src/jev_client.py` is a TypeSafe System One client with model discovery, alias-resolution checks and durable spend and retry safeguards; it asks one noul question per passage (relevance or evidence) and the selector ranks by the returned probability. Integration evidence: [`src/jev_client.py`](https://github.com/tbn5pj/jev-context-compression/blob/4807ff1f64697a3b7cbe1a8dd2000e0de61f3bd8/src/jev_client.py).

## Get started

Set up the environment and replay the saved results without a GPU or TypeSafe access.

```sh
git clone https://github.com/tbn5pj/jev-context-compression.git
cd jev-context-compression
PYTHON_BIN=python3.11 bash scripts/setup.sh
bash scripts/render_saved_figures.sh
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Full tables: [github.com/tbn5pj/jev-context-compression/blob/4807ff1f64697a3b7cbe1a8dd2000e0de61f3bd8/reports/TABLES.md](https://github.com/tbn5pj/jev-context-compression/blob/4807ff1f64697a3b7cbe1a8dd2000e0de61f3bd8/reports/TABLES.md)
- README results: [github.com/tbn5pj/jev-context-compression/blob/4807ff1f64697a3b7cbe1a8dd2000e0de61f3bd8/README.md](https://github.com/tbn5pj/jev-context-compression/blob/4807ff1f64697a3b7cbe1a8dd2000e0de61f3bd8/README.md)

## Limits and data handling

One dataset (HotpotQA), 160 questions, one reader model; student coursework. Passages and questions go to TypeSafe on fresh runs. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 4807ff1f6469](https://github.com/tbn5pj/jev-context-compression/tree/4807ff1f64697a3b7cbe1a8dd2000e0de61f3bd8). Inspected the README, the repository root (no licence file) and `src/jev_client.py` at the pinned commit; the experiments were not rerun on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
