# PBMC 10k Jev annotation by Ivan Osinnii (single-cell RNA-seq pipeline where Jev annotates cell clusters and triages them through five QC gates)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Reproducible Python pipeline on the public 10x Genomics 10k PBMC dataset: Scanpy QC, Scrublet doublet scores, Leiden clustering and marker ranking, then Jev annotates each of the 19 clusters zero-shot from its marker summary and triages it through five gates with calibrated probabilities. Outputs include per-cluster CSV/JSON with the probabilities and reasons, a UMAP figure and a self-contained interactive explorer published on GitHub Pages.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/IOsinnii/pbmc10k-jev-annotation) |
| Maintainer | [Ivan Osinnii](https://github.com/IOsinnii). Independently curated. |
| Format | Python scripts and Jupyter notebook (Scanpy) |
| Requirements | Python with uv; the 10x PBMC dataset (downloaded by the script); a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`02_jev_annotate.py`](https://github.com/IOsinnii/pbmc10k-jev-annotation/blob/8be3bb7306237db904d5c7901b3743f04d088e11/02_jev_annotate.py) at the pinned commit. |

## When to use

- Bioinformaticians testing whether a decision model can do first-pass cluster annotation and QC triage.
- Mismatch: validated cell-type calls; this is one demonstration dataset.

## How it works

`02_jev_annotate.py` sends each cluster summary to Jev with `AsyncTypeSafeClient` from `typesafe-sdk`, asking Choice, Score and Noul questions for the cell type and the five gates. Integration evidence: [`02_jev_annotate.py`](https://github.com/IOsinnii/pbmc10k-jev-annotation/blob/8be3bb7306237db904d5c7901b3743f04d088e11/02_jev_annotate.py).

## Get started

Set up the environment, add your key, then run the three steps.

```sh
git clone https://github.com/IOsinnii/pbmc10k-jev-annotation && cd pbmc10k-jev-annotation
uv venv .venv && uv pip install --python .venv -r requirements.txt
cp .env.example .env   # TYPESAFE_API_KEY
uv run --python .venv python 01_preprocess_pbmc.py && uv run --python .venv python 02_jev_annotate.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Interactive explorer: [iosinnii.github.io/pbmc10k-jev-annotation/](https://iosinnii.github.io/pbmc10k-jev-annotation/)

## Limits and data handling

Cluster marker summaries (no raw reads) go to TypeSafe. Research demo, not a validated annotation tool. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 8be3bb730623](https://github.com/IOsinnii/pbmc10k-jev-annotation/tree/8be3bb7306237db904d5c7901b3743f04d088e11). Inspected the README, licence status (no licence file) and `02_jev_annotate.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
