# Jev Guardrail Benchmark by Bernard Boon Yong Yeow (Jev 1.13, Clef and Clef-flash against three small LLMs as the input guardrail for a shop support chatbot)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A benchmark of one job: deciding which customer messages an online shop's support chatbot should answer. Jev 1.13, Cloudflare's Clef and Clef-flash, and Claude Haiku 4.5, Gemini 3.5 Flash-Lite and GPT-5.6 Luna each get 100 hand-labelled Malaysian-English messages and give pass or block, one of 10 categories and a tone from 1 to 5, measured on correctness, latency and cost. Results, slides and a report from the latest full run are in the repo; a sample run takes about 5 minutes and 7 cents.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Bernardbyy/JevExperiment) |
| Maintainer | [Bernard Boon Yong Yeow](https://github.com/Bernardbyy). Independently curated. |
| Format | Python benchmark + HTML report and slides |
| Requirements | Python; an OpenRouter key for new runs (rebuilding reports from saved results is free). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`core/evaluate.py`](https://github.com/Bernardbyy/JevExperiment/blob/06be08cdcb98e7394e4e8d7879ef8409b86e84a5/core/evaluate.py) at the pinned commit. |

## When to use

- Teams choosing a cheap input guardrail for a support bot who want accuracy, latency and cost side by side on one labelled set.
- Mismatch: general safety benchmarks; it is one shop's 100-message task.

## How it works

`core/evaluate.py` sends Jev three independent typed questions through OpenRouter's Decisions API (`typesafe/jev-1.13`) and gives the LLMs the same wording as a system prompt plus JSON schema (`core/prompt.py` asserts they match). Integration evidence: [`core/evaluate.py`](https://github.com/Bernardbyy/JevExperiment/blob/06be08cdcb98e7394e4e8d7879ef8409b86e84a5/core/evaluate.py).

## Get started

Run the sample benchmark.

```sh
git clone https://github.com/Bernardbyy/JevExperiment && cd JevExperiment
cp .env.example .env   # OpenRouter key
python core/benchmark.py --sample
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Full results: [github.com/Bernardbyy/JevExperiment/tree/06be08cdcb98e7394e4e8d7879ef8409b86e84a5/results/2026-09-22-1724](https://github.com/Bernardbyy/JevExperiment/tree/06be08cdcb98e7394e4e8d7879ef8409b86e84a5/results/2026-09-22-1724)
- Dataset: [github.com/Bernardbyy/JevExperiment/blob/06be08cdcb98e7394e4e8d7879ef8409b86e84a5/guardrail.csv](https://github.com/Bernardbyy/JevExperiment/blob/06be08cdcb98e7394e4e8d7879ef8409b86e84a5/guardrail.csv)

## Limits and data handling

Messages go to OpenRouter and the chosen providers. 100-message dataset; results are from one full run on 2026-09-22. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 06be08cdcb98](https://github.com/Bernardbyy/JevExperiment/tree/06be08cdcb98e7394e4e8d7879ef8409b86e84a5). Inspected the README, licence status (no licence file) and `core/evaluate.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
