# JEV in Business Intent Classification by Roumeliotis et al. (University of Peloponnese code and predictions benchmarking zero-shot Jev against LLMs on Banking77 and ATIS)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code, prediction files and analysis behind a journal article (pending) from four University of Peloponnese researchers. Jev 1.13 classifies every utterance of Banking77 (77 intents, 13,083 messages) and ATIS (8 intents, 5,634) zero-shot, compared with Qwen3.5-4B, Gemma-3-4B and GLM-5.3 cloud, with calibration, selective classification and option-order tests. In the bundled results, Jev scored 77.9% on Banking77 (GLM 80.1%, Qwen 63.9%, Gemma 55.8%) and 86.5% on ATIS, where all three LLMs scored higher (88.7–93.4%).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification) |
| Maintainer | [Konstantinos I. Roumeliotis (Applied-AI-Research-Lab)](https://github.com/Applied-AI-Research-Lab). Independently curated. |
| Format | Python scripts + JSONL predictions + analysis |
| Requirements | Python, `typesafe-sdk` and `TYPESAFE_API_KEY` to rerun Jev; the original corpora (Banking77 from Hugging Face, ATIS from Kaggle) are not redistributed, but predictions include the utterance text. |
| License | [Apache-2.0](https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/blob/90e67c8887bd6849ca4c7d7462a790573880ac02/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev/predict.py`](https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/blob/90e67c8887bd6849ca4c7d7462a790573880ac02/jev/predict.py) at the pinned commit. |

## When to use

- Teams choosing between a decision model and small or cloud LLMs for intent routing in support or booking flows.
- Mismatch: a peer-reviewed result; the article is still pending and the README has no abstract yet.

## How it works

`jev/predict.py` uses `AsyncTypeSafeClient` from `typesafe-sdk` (default model `jev-1.13.0`) with one Choice question over all intent labels per utterance, with raw or humanised label names and optional label-order shuffles; `analysis/compute.py` derives accuracy, F1, ECE, AURC and latency. Integration evidence: [`jev/predict.py`](https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/blob/90e67c8887bd6849ca4c7d7462a790573880ac02/jev/predict.py).

## Get started

Clone, read the analysis results, or download the corpora and rerun Jev with your key.

```sh
git clone https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification jev-intent
cd jev-intent && pip install -r requirements.txt
python prepare_data.py   # after placing Banking77 CSVs in Datasets/banking77/
export TYPESAFE_API_KEY=... && python jev/predict.py --limit 100
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Dataset notes: [github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/blob/90e67c8887bd6849ca4c7d7462a790573880ac02/Datasets/README.md](https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/blob/90e67c8887bd6849ca4c7d7462a790573880ac02/Datasets/README.md)
- Analysis results: [github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/blob/90e67c8887bd6849ca4c7d7462a790573880ac02/analysis/results.json](https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/blob/90e67c8887bd6849ca4c7d7462a790573880ac02/analysis/results.json)

## Limits and data handling

Article and abstract pending at review time; one Jev version (1.13). ATIS licensing depends on the release you use. Results above are read from the bundled `analysis/results.json`, not recomputed.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 90e67c8887bd](https://github.com/Applied-AI-Research-Lab/JEV-System-One-Model-in-Business-Intent-Classification/tree/90e67c8887bd6849ca4c7d7462a790573880ac02). Inspected the README, LICENSE and `jev/predict.py` at the pinned commit; the scripts were not rerun on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
