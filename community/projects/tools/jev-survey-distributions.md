# Jev survey distributions by Zengqing Wu and Chuan Xiao (reproduction code: can Jev's answer probabilities stand in for survey populations?)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Reproduction package for "Can Model Answer Probabilities Represent Survey Populations? Conditional Prediction and Joint Validity in Jev Survey Simulation". It reconstructs the reported estimates from cached Jev Choice responses (pinned `jev-1.14.0`) and separately obtained OpinionQA survey files, covering population answer shares, prediction given recorded answers and joint completion; the order-compatibility check runs from bundled outputs alone.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wuzengqing001225/jev-survey-distributions) |
| Maintainer | [Zengqing Wu](https://github.com/wuzengqing001225) and Chuan Xiao (University of Osaka). Independently curated. |
| Format | Python reproduction scripts + cached model responses |
| Requirements | Python 3.12; no API key for reproduction; OpinionQA human response files obtained under the provider's terms for the full run. |
| License | [MIT](https://github.com/wuzengqing001225/jev-survey-distributions/blob/4a27100a348e818c297277c13782d9111634f391/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`revision_study2/s2_run.py`](https://github.com/wuzengqing001225/jev-survey-distributions/blob/4a27100a348e818c297277c13782d9111634f391/revision_study2/s2_run.py) at the pinned commit. |

## When to use

- Social-science and survey researchers testing whether decision-model probabilities can simulate respondents, and where that breaks.
- Mismatch: a ready survey-simulation tool; the authors limit the results to the pinned Jev version and these binary cases.

## How it works

Cached Jev Choice answers ship with the release; `revision_study2/s2_run.py` is the collection script that called TypeSafe's System One API (`api.typesafe.ai`, key from `models.json` settings), and `reproduce.py` rebuilds the tables without new calls. Integration evidence: [`revision_study2/s2_run.py`](https://github.com/wuzengqing001225/jev-survey-distributions/blob/4a27100a348e818c297277c13782d9111634f391/revision_study2/s2_run.py).

## Get started

Install the numerical dependency, verify the release and run the label-free check.

```sh
git clone https://github.com/wuzengqing001225/jev-survey-distributions && cd jev-survey-distributions
python -m pip install -r requirements.txt
python verify_release.py
python order_compatibility.py --output results
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Third-party notices: [github.com/wuzengqing001225/jev-survey-distributions/blob/4a27100a348e818c297277c13782d9111634f391/THIRD_PARTY_NOTICES.md](https://github.com/wuzengqing001225/jev-survey-distributions/blob/4a27100a348e818c297277c13782d9111634f391/THIRD_PARTY_NOTICES.md)

## Limits and data handling

Survey data are not included and are not covered by MIT; read THIRD_PARTY_NOTICES.md. The code makes no model calls during reproduction.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 4a27100a348e](https://github.com/wuzengqing001225/jev-survey-distributions/tree/4a27100a348e818c297277c13782d9111634f391). Inspected the README, LICENSE and `revision_study2/s2_run.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
