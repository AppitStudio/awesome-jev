# Text classification with Jev by Abhy Desai (Jev against Claude Haiku 5.5, Gemini 3.5 Flash-Lite and a fine-tuned DistilBERT on IMDB, AG News and Banking77)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Benchmark repo that runs Jev 1.14 zero-shot on the full IMDB, AG News and Banking77 test sets and compares it with two chat models on a shared 500-row sample and with a fine-tuned DistilBERT. The README reports Jev at 95.7% on IMDB, 87.5% on AG News and 79.8% on Banking77 (85.9% with one-line class descriptions), about level with the chat models at roughly a third of their cost, while DistilBERT leads on AG News and Banking77. Metrics files are committed, and a new dataset needs one folder and one schema file.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/abhydesai/jev-text-classification) |
| Maintainer | [Abhy Desai (abhydesai)](https://github.com/abhydesai). Independently curated. |
| Format | Python benchmark scripts + results |
| Requirements | Python 3; an OpenRouter API key (Jev and the chat models are all called through OpenRouter). |
| License | [MIT](https://github.com/abhydesai/jev-text-classification/blob/476154cdc9fb20442cb953e3219e276b2e556a68/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`classify_with_jev.py`](https://github.com/abhydesai/jev-text-classification/blob/476154cdc9fb20442cb953e3219e276b2e556a68/classify_with_jev.py) at the pinned commit. |

## When to use

- Teams deciding whether Jev with no training data is good enough for a text classification task, or whether to fine-tune a small model.
- Mismatch: a general leaderboard; three public datasets, run by the author.

## How it works

`classify_with_jev.py` sends each row with the class names as a `choice` question to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`, model `typesafe/jev-1.14`); `score_predictions.py` and `compare_models_on_shared_rows.py` build the tables. Integration evidence: [`classify_with_jev.py`](https://github.com/abhydesai/jev-text-classification/blob/476154cdc9fb20442cb953e3219e276b2e556a68/classify_with_jev.py).

## Get started

Install the requirements, prepare the datasets and run the Jev classifier on one of them.

```sh
git clone https://github.com/abhydesai/jev-text-classification && cd jev-text-classification
pip install -r requirements.txt
export OPENROUTER_API_KEY=...
python prepare_datasets.py
python classify_with_jev.py --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results: [github.com/abhydesai/jev-text-classification/tree/main/results](https://github.com/abhydesai/jev-text-classification/tree/main/results)

## Limits and data handling

Rows go to OpenRouter and TypeSafe. Results and costs are the author's own runs (costs as reported by OpenRouter in December 2026).

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 476154cdc9fb](https://github.com/abhydesai/jev-text-classification/tree/476154cdc9fb20442cb953e3219e276b2e556a68). Inspected the README, LICENSE and `classify_with_jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
