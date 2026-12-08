# Jev & Laya LLM decision-model cookbook (Korean) by no-wave (Python notebooks for a Korean e-book on designing, calibrating and distilling Jev decisions)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Companion code, in Korean, for the e-book "Jev & Laya LLM 결정 모델 쿡북 with Python". Twenty-four Jupyter notebooks cover decision models, the Jev API, calibration, question design, routing cascades, guardrails and reranking, LLM hybrids, evaluation, a prompt firewall, RAG routing and multi-agent setups, then move to distilling Jev's judgments into the open Laya model on your own GPU (teacher distributions, fine-tuning, temperature scaling, registry regression and serving). The book itself is sold through Korean e-book stores; the notebooks are on GitHub.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/no-wave/jev-llm) |
| Maintainer | [no-wave](https://github.com/no-wave). Independently curated. |
| Format | Jupyter notebooks (Python) |
| Requirements | Python with the packages in `requirements.txt`, a TypeSafe API key for the Jev chapters, and a GPU plus Hugging Face access for the Laya distillation chapters. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`nb02_Jev_API.ipynb`](https://github.com/no-wave/jev-llm/blob/e46fe797827ffb83f30f253ce2208933da8bc99e/nb02_Jev_API.ipynb) at the pinned commit. |

## When to use

- Korean-speaking engineers who want a structured course on Jev decisions and on distilling them to an on-premises model.
- Mismatch: non-Korean readers; the notebooks and book are in Korean.

## How it works

`nb02_Jev_API.ipynb` and later notebooks call `https://api.typesafe.ai` (`JEV_URL`) with `TYPESAFE_API_KEY` from `example.env`; the Laya chapters load a local Qwen model with transformers and train it on Jev's distributions. Integration evidence: [`nb02_Jev_API.ipynb`](https://github.com/no-wave/jev-llm/blob/e46fe797827ffb83f30f253ce2208933da8bc99e/nb02_Jev_API.ipynb).

## Get started

Clone, copy the example env file, add your key and open the notebooks in order.

```sh
git clone https://github.com/no-wave/jev-llm && cd jev-llm
pip install -r requirements.txt
cp example.env .env      # set TYPESAFE_API_KEY
jupyter lab nb00_Setup.ipynb
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Routing cascade chapter: [github.com/no-wave/jev-llm/blob/e46fe797827ffb83f30f253ce2208933da8bc99e/nb05_Routing_Cascade.ipynb](https://github.com/no-wave/jev-llm/blob/e46fe797827ffb83f30f253ce2208933da8bc99e/nb05_Routing_Cascade.ipynb)
- Distillation chapter: [github.com/no-wave/jev-llm/blob/e46fe797827ffb83f30f253ce2208933da8bc99e/nb13_Teacher_Distribution.ipynb](https://github.com/no-wave/jev-llm/blob/e46fe797827ffb83f30f253ce2208933da8bc99e/nb13_Teacher_Distribution.ipynb)
- E-book (Yes24): [www.yes24.com/product/goods/197288550](https://www.yes24.com/product/goods/197288550)

## Limits and data handling

Notebook states and questions go to TypeSafe; the distillation chapters download and fine-tune models locally. The full explanations are in the paid e-book. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit e46fe797827f](https://github.com/no-wave/jev-llm/tree/e46fe797827ffb83f30f253ce2208933da8bc99e). Inspected the README, the repository root (no licence file) and `nb02_Jev_API.ipynb` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
