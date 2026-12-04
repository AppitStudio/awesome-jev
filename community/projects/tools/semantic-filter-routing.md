# semantic-filter-routing by NitinMohan03 (does Jev's calibrated confidence cut strong-LLM calls in cheap-model routing for semantic filters?)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Student research project that routes SemBench semantic-filter records through a cheap scorer, accepting high scores, rejecting low ones and sending the middle to a strong LLM, and asks whether Jev 1.14 as the cheap scorer skips more strong-LLM calls with less threshold tuning than a small Qwen model used as is or calibrated. It studies calls saved at a fixed precision/recall target, untuned thresholds, transfer to unseen filters and failure cases. A dry run with synthetic scorers works offline; the real run uses free Kaggle or Colab GPUs plus about $0.30 of Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/NitinMohan03/semantic-filter-routing) |
| Maintainer | [NitinMohan03](https://github.com/NitinMohan03). Independently curated. |
| Format | Python research package + notebooks |
| Requirements | Python 3.11+; a TypeSafe API key for the real run; a free Kaggle or Colab T4 for the open-weight models. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`semroute/scorers/jev.py`](https://github.com/NitinMohan03/semantic-filter-routing/blob/42b214916d9d97126d68fd25129903afb340f02a/semroute/scorers/jev.py) at the pinned commit. |

## When to use

- Anyone designing cheap-model-first routing for LLM filters who wants to know whether a calibrated decision model helps.
- Mismatch: finished results; the repo is a study in progress (the dry run's numbers are not findings).

## How it works

`semroute/scorers/jev.py` scores each record with `jev-1.14.0` on the TypeSafe API (`/v1/systemone`), using the yes/no probability and choice confidence; `scripts/probe_jev.py` checks the endpoint, and scores are cached in SQLite and replayed offline. Integration evidence: [`semroute/scorers/jev.py`](https://github.com/NitinMohan03/semantic-filter-routing/blob/42b214916d9d97126d68fd25129903afb340f02a/semroute/scorers/jev.py).

## Get started

Run the offline dry run first, then follow `docs/free_compute.md` for the real run.

```sh
git clone https://github.com/NitinMohan03/semantic-filter-routing && cd semantic-filter-routing
pip install -e ".[dev,plots]"
python scripts/download_sembench.py
pytest
python scripts/reproduce.py configs/dryrun.yaml
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Plan and decision log: [github.com/NitinMohan03/semantic-filter-routing/blob/main/docs/PLAN.md](https://github.com/NitinMohan03/semantic-filter-routing/blob/main/docs/PLAN.md)

## Limits and data handling

Records go to TypeSafe in the real run. The strong LLM is an open 14B model rather than a frontier model, which the README notes as a deviation. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 42b214916d9d](https://github.com/NitinMohan03/semantic-filter-routing/tree/42b214916d9d97126d68fd25129903afb340f02a). Inspected the README, licence status (no licence file) and `semroute/scorers/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
