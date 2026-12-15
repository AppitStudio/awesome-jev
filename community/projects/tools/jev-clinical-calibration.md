# jev-clinical-calibration by Avnish Deobhakta (pre-registered test of Jev's calibrated probabilities on clinical diagnosis cases)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code, data and results for a pre-registered study of whether Jev 1.13's calibrated probabilities hold up in clinical diagnosis, with Claude Opus 5 and 5.5 as reference points, on DDXPlus (n = 1,000), ophthalmic complaints (n = 80) and Semigran vignettes (n = 45). Among the findings: Jev gave exactly 0% to the true diagnosis in 62 DDXPlus cases.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/avnish-deobhakta/jev-clinical-calibration) |
| Maintainer | [avnish-deobhakta](https://github.com/avnish-deobhakta) (Avnish Deobhakta). Independently curated. |
| Format | Python study repository (versioned harness, Colab notebooks, results) |
| Requirements | Python and the included data for analysis. New Jev runs go through OpenRouter (`OPENROUTER_API_KEY`); new Claude runs need an Anthropic key. |
| License | [MIT](https://github.com/avnish-deobhakta/jev-clinical-calibration/blob/61117b7aa3b08517f6bd432ce5f3ca01bc7c7a84/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`code/current/clients.py`](https://github.com/avnish-deobhakta/jev-clinical-calibration/blob/61117b7aa3b08517f6bd432ce5f3ca01bc7c7a84/code/current/clients.py) at the pinned commit. |

## When to use

- You are considering Jev for clinical or other high-stakes triage and want independent calibration evidence.
- Mismatch: a production tool; this is research code and not medical advice.

## How it works

`code/current/clients.py` calls Jev pinned to `jev-1.13` through OpenRouter's `/api/v1/systemone` and records the resolved model version and harness commit with every result row. `analyze.py` computes accuracy and calibration. Integration evidence: [`code/current/clients.py`](https://github.com/avnish-deobhakta/jev-clinical-calibration/blob/61117b7aa3b08517f6bd432ce5f3ca01bc7c7a84/code/current/clients.py).

## Get started

Clone and re-run the analysis from the logged results without calling a model.

```sh
git clone https://github.com/avnish-deobhakta/jev-clinical-calibration
cd jev-clinical-calibration/code/current
python analyze.py   # see the README for inputs
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Pre-registration: [osf.io/fpmg3](https://osf.io/fpmg3)
- Results summary: [github.com/avnish-deobhakta/jev-clinical-calibration/blob/61117b7aa3b08517f6bd432ce5f3ca01bc7c7a84/results/summary.md](https://github.com/avnish-deobhakta/jev-clinical-calibration/blob/61117b7aa3b08517f6bd432ce5f3ca01bc7c7a84/results/summary.md)
- Related listing: [Knowing is not using](knowing-is-not-using.md)

## Limits and data handling

Preprint not yet linked; the findings are the author's and were not re-run by this catalog. Research only, not for clinical use. Some data sets carry their own licenses (see the README's data table).

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 61117b7aa3b0](https://github.com/avnish-deobhakta/jev-clinical-calibration/tree/61117b7aa3b08517f6bd432ce5f3ca01bc7c7a84). Inspected the README, LICENSE and `code/current/clients.py` at the pinned commit; the analysis was not run on the review host. Listed as a Jev-centred evaluation with LLM reference points, like the Knowing is not using listing. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
