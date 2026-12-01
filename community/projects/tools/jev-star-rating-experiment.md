# Jev on star ratings by Gui-Rigaud (course experiment comparing Jev 1.13 with two LLMs on Score, Choice and Noul over 200 Yelp reviews, with cost, latency, calibration and blind audit)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Computational Creativity coursework experiment: Jev (`typesafe/jev-1.13` through OpenRouter's Decisions API) against `gpt-4.1-nano` and a second OpenAI model with structured JSON output, on Score, Choice and Noul questions over a stratified sample of 200 Yelp reviews (40 per star level). The committed report covers agreement, cost per 1,000 decisions, latency, throughput, calibration bands and a blind human audit; in it Jev is the fastest and cheapest of the three and scores 74.5% exact on star Score. Portuguese documentation; raw outputs and tables included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Gui-Rigaud/jev-with-star-rating) |
| Maintainer | [Gui-Rigaud](https://github.com/Gui-Rigaud). Independently curated. |
| Format | Python experiment scripts with committed results |
| Requirements | Python 3; an OpenRouter API key (Jev is called through OpenRouter). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/clients.py`](https://github.com/Gui-Rigaud/jev-with-star-rating/blob/52aae008231211fda91772b1b639da773de4ba5d/src/clients.py) at the pinned commit. |

## When to use

- Readers who want a small, documented comparison of Jev and LLMs on review rating.
- Mismatch: a general benchmark; it is one dataset and 200 items.

## How it works

`src/clients.py` sends condition A to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with `typesafe/jev-1.13` and parses the typed choice, score and Noul answers. Integration evidence: [`src/clients.py`](https://github.com/Gui-Rigaud/jev-with-star-rating/blob/52aae008231211fda91772b1b639da773de4ba5d/src/clients.py).

## Get started

Prepare the sample, fill the blind mini answer key, then run the conditions and the report.

```sh
git clone https://github.com/Gui-Rigaud/jev-with-star-rating && cd jev-with-star-rating
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python src/prepara_dados.py
.venv/bin/python -m src.run_experiment --modo escala --condicoes A B C
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Final report (Portuguese): [github.com/Gui-Rigaud/jev-with-star-rating/blob/main/RELATORIO.md](https://github.com/Gui-Rigaud/jev-with-star-rating/blob/main/RELATORIO.md)

## Limits and data handling

Reviews go to OpenRouter and the model providers. Coursework, single dataset; condition C completed far fewer items, so compare on the paired subset in the report. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 52aae0082312](https://github.com/Gui-Rigaud/jev-with-star-rating/tree/52aae008231211fda91772b1b639da773de4ba5d). Inspected the README, licence status (no licence file) and `src/clients.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
