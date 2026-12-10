# Jevert by Mario Martinez (find the topics in survey answers, reviews or posts the way a human coder would, with Jev answering every small sorting question and the full log kept)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

A topic-finding workflow for piles of short texts. A local BERTopic-style pass (SentenceTransformers, UMAP, HDBSCAN, c-TF-IDF) drafts topics; Jev then screens labels for catch-alls, decides which small topics survive consolidation and re-scores every text against the locked codebook, asking each question several times in rotated option order and using agreement as the confidence signal. A human Label Review step sits in the middle. Thresholds are locked in `protocol.yaml` before any spend, the model is pinned to `jev-1.14.0`, and every question, answer, rule and override goes into an append-only `log.sqlite`. Outputs `tagged.csv`, `codebook.csv` and an offline `report.html`. The author makes no accuracy claim; the point is an auditable process. English only.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mariommg/jevert) |
| Maintainer | [Mario Martinez (mariommg)](https://github.com/mariommg). Independently curated. |
| Format | Python CLI (uv), v0.1.0 |
| Requirements | Python 3.10+, uv, about 1.2 GB for packages plus a 90 MB embedding model, and a TypeSafe key (stored in the OS keychain via `jevert auth set`). Jev calls are billed by TypeSafe. |
| License | [MIT](https://github.com/mariommg/jevert/blob/a368b0e2188d81622269b2de674f6e4587668f36/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jevert/judge.py`](https://github.com/mariommg/jevert/blob/a368b0e2188d81622269b2de674f6e4587668f36/src/jevert/judge.py) at the pinned commit. |

## When to use

- Coding open-ended survey answers, reviews or posts into topics when you must defend each tag to a reviewer.
- Mismatch: a quick one-off summary of a few texts, non-English corpora, or texts that need several topics per row.

## How it works

`src/jevert/judge.py` (`JevJudge`) uses `AsyncTypeSafeClient` from `typesafe-sdk` with Choice and Noul questions, pinned to `jev-1.14.0`; answers are cached in the run log so a stopped run resumes without paying twice. Integration evidence: [`src/jevert/judge.py`](https://github.com/mariommg/jevert/blob/a368b0e2188d81622269b2de674f6e4587668f36/src/jevert/judge.py).

## Get started

Install with uv, store your TypeSafe key, set up a run from a CSV and run it; the run stops at Label Review for your edits.

```sh
git clone https://github.com/mariommg/jevert.git && cd jevert
uv sync
uv run jevert auth set
uv run jevert init path/to/your_texts.csv
uv run jevert run run-01
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (method, presets, costs, caveats): [github.com/mariommg/jevert/blob/a368b0e2188d81622269b2de674f6e4587668f36/README.md](https://github.com/mariommg/jevert/blob/a368b0e2188d81622269b2de674f6e4587668f36/README.md)
- Examples: [github.com/mariommg/jevert/tree/a368b0e2188d81622269b2de674f6e4587668f36/examples](https://github.com/mariommg/jevert/tree/a368b0e2188d81622269b2de674f6e4587668f36/examples)

## Limits and data handling

Text content is sent to TypeSafe during screening, consolidation and re-scoring. The README states no accuracy benchmark; Jev's option-order bias is mitigated by repeats, not removed. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit a368b0e2188d](https://github.com/mariommg/jevert/tree/a368b0e2188d81622269b2de674f6e4587668f36). Inspected the README, LICENSE and `src/jevert/judge.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
