# Does Jev use confidence to drive abstention? by Roberto Infante (preregistered replication of Kumaran et al. 2026 on Jev)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A replication of Phases 1–2 of Kumaran et al. (2026, Nature Machine Intelligence) on `jev-1.13.0`, using the paper's own 1,000 main and 1,000 calibration questions, with hypotheses preregistered before the abstention data was examined. Jev's chosen-option probability is read directly as confidence; the report covers calibration (raw ECE about 0.03), AUROC for correctness, native abstention and its implied threshold, and repeat-request stability (Jev is not fully deterministic). Every request and response is saved, so the tables rebuild without a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rdji20/jev-confidence-drives-abstention) |
| Maintainer | [Roberto Infante (rdji20)](https://github.com/rdji20). Independently curated. |
| Format | Python research package, data, preregistration and report |
| Requirements | Python 3.13 and `requirements.txt`; a TypeSafe API key only to collect data again. |
| License | [MIT](https://github.com/rdji20/jev-confidence-drives-abstention/blob/39bb3c662018bcf9700025254b9eb4fae3329ed7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jevconf/client.py`](https://github.com/rdji20/jev-confidence-drives-abstention/blob/39bb3c662018bcf9700025254b9eb4fae3329ed7/jevconf/client.py) at the pinned commit. |

## When to use

- Checking whether Jev's probabilities are calibrated enough to drive answer-or-abstain policies, with saved raw data you can re-analyse.
- Mismatch: claims about later Jev versions, or Phases 3–4 of the paper (steering needs model internals the API does not expose).

## How it works

`jevconf/client.py` calls `https://api.typesafe.ai/v1/systemone` with `jev-1.13.0` and caches each request/response under `results/raw_responses/`; `jevconf/analysis.py` and `jevconf/metrics.py` build the report. Integration evidence: [`jevconf/client.py`](https://github.com/rdji20/jev-confidence-drives-abstention/blob/39bb3c662018bcf9700025254b9eb4fae3329ed7/jevconf/client.py).

## Get started

Create a virtualenv, install the requirements and rebuild the report from the saved responses (no key needed).

```sh
git clone https://github.com/rdji20/jev-confidence-drives-abstention.git && cd jev-confidence-drives-abstention
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m jevconf analyze
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results report: [github.com/rdji20/jev-confidence-drives-abstention/blob/39bb3c662018bcf9700025254b9eb4fae3329ed7/results/REPORT.md](https://github.com/rdji20/jev-confidence-drives-abstention/blob/39bb3c662018bcf9700025254b9eb4fae3329ed7/results/REPORT.md)
- Preregistration: [github.com/rdji20/jev-confidence-drives-abstention/blob/39bb3c662018bcf9700025254b9eb4fae3329ed7/PREREGISTRATION.md](https://github.com/rdji20/jev-confidence-drives-abstention/blob/39bb3c662018bcf9700025254b9eb4fae3329ed7/PREREGISTRATION.md)
- Saved raw responses: [github.com/rdji20/jev-confidence-drives-abstention/tree/39bb3c662018bcf9700025254b9eb4fae3329ed7/results/raw_responses](https://github.com/rdji20/jev-confidence-drives-abstention/tree/39bb3c662018bcf9700025254b9eb4fae3329ed7/results/raw_responses)

## Limits and data handling

One model version (`jev-1.13.0`) and one question set; findings are the author's. Questions come from the paper's OSF repository. Collecting data again spends TypeSafe credit.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 39bb3c662018](https://github.com/rdji20/jev-confidence-drives-abstention/tree/39bb3c662018bcf9700025254b9eb4fae3329ed7). Inspected the README, LICENSE and `jevconf/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
