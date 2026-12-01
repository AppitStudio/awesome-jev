# Jev-guided modality weighting for depression detection by Je-Oh Chun and Sang-Woong Lee (ICNGC 2026 paper code: Jev rates how informative text, audio and video descriptions are, and the scores reweight a screening model)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code, protocols and aggregate results for an ICNGC 2026 paper. For each interview response, Jev (`jev-1.13.0`, no fine-tuning) scores how informative the text, audio and visual observation descriptions are; the scores become three multipliers that scale the modality representations of a depression-screening predictor on DAIC-WOZ. On the 46-participant test set the Jev weights raise macro-F1 over no adjustment and a learned gate, but not average precision. A standard-library demo and offline unit tests run without data or a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ZEO1122/jev-modality-weighting) |
| Maintainer | Je-Oh Chun and Sang-Woong Lee, Gachon University ([ZEO1122](https://github.com/ZEO1122)). Independently curated. |
| Format | Python research code (demo, unit tests, study scripts) |
| Requirements | Python 3 (NumPy for tests); DAIC-WOZ access under its own licence and a TypeSafe API key to rerun the studies. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`experiments/jev_router/serialization_study/jev_adapter.py`](https://github.com/ZEO1122/jev-modality-weighting/blob/17f307d2b3c7c13e79a937e3a1d9683462c39f56/experiments/jev_router/serialization_study/jev_adapter.py) at the pinned commit. |

## When to use

- Researchers studying decision-model scores as interpretable weights in multimodal prediction.
- Mismatch: clinical screening; this is a research study, not a diagnostic tool.

## How it works

`experiments/jev_router/serialization_study/jev_adapter.py` sends each response's observation descriptions with Score questions to `https://api.typesafe.ai/v1/systemone` (`jev-1.13.0`) under the recorded interface contract and caches the scores. Integration evidence: [`experiments/jev_router/serialization_study/jev_adapter.py`](https://github.com/ZEO1122/jev-modality-weighting/blob/17f307d2b3c7c13e79a937e3a1d9683462c39f56/experiments/jev_router/serialization_study/jev_adapter.py).

## Get started

Run the synthetic demo and the offline tests.

```sh
git clone https://github.com/ZEO1122/jev-modality-weighting && cd jev-modality-weighting
python3 demo/weighting.py
python -m pip install numpy && python -m unittest discover -s tests -v
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results table and reproducibility scope (README): [github.com/ZEO1122/jev-modality-weighting#results](https://github.com/ZEO1122/jev-modality-weighting#results)

## Limits and data handling

Participant-level data is not included; DAIC-WOZ needs its own access agreement. Rerunning the studies sends observation descriptions to TypeSafe. Small test set (46 participants). No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 17f307d2b3c7](https://github.com/ZEO1122/jev-modality-weighting/tree/17f307d2b3c7c13e79a937e3a1d9683462c39f56). Inspected the README, licence status (no licence file) and `experiments/jev_router/serialization_study/jev_adapter.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
