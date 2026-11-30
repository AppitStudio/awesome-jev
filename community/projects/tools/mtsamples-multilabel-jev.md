# MTSamples multi-label study by Guilherme Vanderley, POLI/UPE (undergraduate thesis comparing TF-IDF classifiers with typed decision models, Jev first, on clinical notes)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Undergraduate thesis code (Computer Engineering, POLI/UPE). It reframes the MTSamples clinical-transcription corpus as multi-label, since 91% of distinct notes appear under two to five labels, defines a leakage-free protocol, and compares classical TF-IDF methods (binary relevance, classifier chains, label powerset, ML-kNN) with typed decision models: Jev via the API as the main one and an optional local Strands Decider, under the same folds, decision strategies and metrics, with proper statistical tests. Portuguese README and notebooks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/GuilhermeVDG/tcc-mtsamples) |
| Maintainer | [Guilherme Vanderley](https://github.com/GuilhermeVDG). Independently curated. |
| Format | Python research code, scripts and Colab notebooks |
| Requirements | Python 3 with the listed requirements; a TypeSafe API key to rerun the Jev step. |
| License | [MIT](https://github.com/GuilhermeVDG/tcc-mtsamples/blob/04482113bb2fa714cfb615d6fa28bd1010a29315/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/mtml/decision_models.py`](https://github.com/GuilhermeVDG/tcc-mtsamples/blob/04482113bb2fa714cfb615d6fa28bd1010a29315/src/mtml/decision_models.py) at the pinned commit. |

## When to use

- Researchers comparing decision models with classical multi-label baselines on text.
- Mismatch: clinical use; it is an academic study.

## How it works

`src/mtml/decision_models.py` asks one Noul per label plus a Choice through `https://api.typesafe.ai/v1/systemone`; saved predictions are in `results/preds/`. Integration evidence: [`src/mtml/decision_models.py`](https://github.com/GuilhermeVDG/tcc-mtsamples/blob/04482113bb2fa714cfb615d6fa28bd1010a29315/src/mtml/decision_models.py).

## Get started

Install the requirements and run the numbered scripts.

```sh
git clone https://github.com/GuilhermeVDG/tcc-mtsamples && cd tcc-mtsamples
pip install -r requirements.txt
python scripts/01_build_dataset.py --download
python scripts/02_make_splits.py
python scripts/07_run_decision_model.py   # Jev step, needs TYPESAFE_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Notebooks: [github.com/GuilhermeVDG/tcc-mtsamples/tree/main/notebooks](https://github.com/GuilhermeVDG/tcc-mtsamples/tree/main/notebooks)

## Limits and data handling

Clinical transcriptions (public MTSamples data) are sent to TypeSafe when rerun.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 04482113bb2f](https://github.com/GuilhermeVDG/tcc-mtsamples/tree/04482113bb2fa714cfb615d6fa28bd1010a29315). Inspected the README, LICENSE and `src/mtml/decision_models.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
