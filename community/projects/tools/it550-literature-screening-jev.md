# IT550 literature screening comparison by hit-by-git (Jev against GPT-OSS-120B, Llama 3.3 and Qwen3-Next-80B on 12,236 papers)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

University major project that screens the same 12,236-paper fact-checking literature corpus with four models, Jev's Noul include/exclude decision and three open LLMs, then compares them: pairwise agreement, all 16 vote patterns, consensus and disagreement files, a 600-sample human audit with confusion matrices, Jev repeat stability and threshold sensitivity. The reports and per-record CSVs are committed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hit-by-git/IT550_major_project_202511009) |
| Maintainer | [hit-by-git](https://github.com/hit-by-git). Independently curated. |
| Format | Python pipelines + evaluation reports |
| Requirements | Python; a TypeSafe API key for the Jev pipeline; access to the three LLMs for their pipelines. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_pipeline/main.py`](https://github.com/hit-by-git/IT550_major_project_202511009/blob/4e11137c83adc5ef823dcb8ca51aeedb8b76ebd6/jev_pipeline/main.py) at the pinned commit. |

## When to use

- Researchers weighing a decision model against LLMs for systematic-review screening.
- Mismatch: a ready-made screening tool; this is a course project with committed results.

## How it works

`jev_pipeline/main.py` sends each paper's metadata to Jev (`jev-latest`) as one Noul inclusion question with `AsyncTypeSafeClient` and writes probabilities to `results_jev.csv`; separate folders run and compare the other models. Integration evidence: [`jev_pipeline/main.py`](https://github.com/hit-by-git/IT550_major_project_202511009/blob/4e11137c83adc5ef823dcb8ca51aeedb8b76ebd6/jev_pipeline/main.py).

## Get started

Read the comprehensive report first, then rerun the Jev pipeline on the corpus.

```sh
git clone https://github.com/hit-by-git/IT550_major_project_202511009 && cd IT550_major_project_202511009
export TYPESAFE_API_KEY=...
python jev_pipeline/main.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Comprehensive evaluation report: [github.com/hit-by-git/IT550_major_project_202511009/blob/main/JEV_comprehensive_evaluation_report.md](https://github.com/hit-by-git/IT550_major_project_202511009/blob/main/JEV_comprehensive_evaluation_report.md)

## Limits and data handling

Paper titles and abstracts go to TypeSafe. Findings are the student's own runs and audit on one corpus. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 4e11137c83ad](https://github.com/hit-by-git/IT550_major_project_202511009/tree/4e11137c83adc5ef823dcb8ca51aeedb8b76ebd6). Inspected the README, licence status (no licence file) and `jev_pipeline/main.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
