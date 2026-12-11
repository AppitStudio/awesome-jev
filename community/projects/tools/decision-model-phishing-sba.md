# Efficient Phishing Website Detection with Typed Decision Models (arXiv paper and code: Jev and seven open-weight decision models as a cheap first-stage phishing filter)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A two-stage phishing detector: a decision model answers twelve yes/no indicator questions about a page's URL and a compact HTML report, a small classifier turns the probabilities into a score, and only pages above a release threshold go to a slower, stronger model. The paper evaluates seven open-weight decision models and Jev 1.14. On the Putra dataset the first stage alone reaches F1 0.92–0.97, and the best open-weight models match or exceed Jev; when phishing is rare it passes about one page in ten onward, cutting runtime six- to sevenfold. Settings did not transfer to the newer PhreshPhish dataset until the small classifier was retrained on 500–1,000 labelled pages.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sbaresearch/decisionModelPhishing) |
| Maintainer | [SBA Research](https://github.com/sbaresearch) (Georg Goldenits, Sebastian Raubitzek, Ahmad Mohsin, Helge Janicke, Andreas Ekelhart). Independently curated. |
| Format | Research paper (arXiv 2612.16558) + Python scripts |
| Requirements | Python with the scripts' dependencies; the Putra (Zenodo) and PhreshPhish (Hugging Face) datasets; a TypeSafe key for the Jev runs and local hardware for the open-weight models. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/gastronomy/status/2131234621207502967)). |
| Jev evidence | [`run_model_analysis.py`](https://github.com/sbaresearch/decisionModelPhishing/blob/42b9dda5a455b501a2f284ecf5cefbcf3cb7aeeb/run_model_analysis.py) at the pinned commit. |

## When to use

- Designing a cheap pre-filter for phishing or other security triage where an expensive model should only see suspicious items.
- Mismatch: a ready-to-run detector; the repository is research code with a minimal README.

## How it works

`run_model_analysis.py` builds the indicator questions (single Noul, Choice, or twelve indicators plus the Noul) and, for `jev-1.14.0`, posts `{model, state, questions}` to `https://api.typesafe.ai/v1/systemone`; open-weight models run locally through the same question set. Integration evidence: [`run_model_analysis.py`](https://github.com/sbaresearch/decisionModelPhishing/blob/42b9dda5a455b501a2f284ecf5cefbcf3cb7aeeb/run_model_analysis.py).

## Get started

Read the paper, download the datasets the README links, then adapt the scripts.

```sh
git clone https://github.com/sbaresearch/decisionModelPhishing.git && cd decisionModelPhishing
# download Putra (Zenodo 8041387) and PhreshPhish (Hugging Face) as described in the README
python run_model_analysis.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Paper: [arxiv.org/abs/2612.16558](https://arxiv.org/abs/2612.16558)
- Analysis script: [github.com/sbaresearch/decisionModelPhishing/blob/42b9dda5a455b501a2f284ecf5cefbcf3cb7aeeb/run_model_analysis.py](https://github.com/sbaresearch/decisionModelPhishing/blob/42b9dda5a455b501a2f284ecf5cefbcf3cb7aeeb/run_model_analysis.py)
- HTML summarisation: [github.com/sbaresearch/decisionModelPhishing/blob/42b9dda5a455b501a2f284ecf5cefbcf3cb7aeeb/html_truncation_github.py](https://github.com/sbaresearch/decisionModelPhishing/blob/42b9dda5a455b501a2f284ecf5cefbcf3cb7aeeb/html_truncation_github.py)

## Limits and data handling

Research code without a licence file or setup guide; the paper reports that settings need refitting when incoming pages change. Jev runs send page URLs and HTML summaries to TypeSafe. Not peer reviewed at the time of review.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 42b9dda5a455](https://github.com/sbaresearch/decisionModelPhishing/tree/42b9dda5a455b501a2f284ecf5cefbcf3cb7aeeb). Inspected the arXiv abstract and method section, the repository README, root (no licence file) and `run_model_analysis.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
