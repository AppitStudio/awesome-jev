# decision-model-canary by markjacksonfishing (black-box canary and exact-probability tests for hosted decision models, including TypeSafe Jev 1.14)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Two black-box tests run on the same inputs against four hosted decision models (OpenAI `gpt-6-luna`, TypeSafe `jev-1.14.0`, Cloudflare `clef` and `clef-flash`) on 2026-12-09: a canary that hides one fact at the start, middle or end of filler text to check the whole input is read, and 100 "bags" with stated token counts so the true probability of each colour is known exactly. In this single run Jev read up to 253,036 tokens with its long-context header and was the only model whose four-way choice was accurate (4.9% wrong threshold decisions), while its two-way "is this colour" form was its weak spot.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/markjacksonfishing/decision-model-canary) |
| Maintainer | [markjacksonfishing](https://github.com/markjacksonfishing). Independently curated. |
| Format | Python scripts, raw JSONL responses and charts |
| Requirements | Python 3 and the key for each model you rerun (`TYPESAFE_API_KEY` for Jev; `JEV_LONG=1` adds the long-context header). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/markjacksonfishing/decision-model-canary/blob/80b8ae691056713144af6633e19ed4e206c85d75/jev.py) at the pinned commit. |

## When to use

- Builders choosing between hosted decision models who want to know whether long inputs are fully read and which question form (yes/no, multi-way choice, two-way choice) gives trustworthy probabilities.
- Mismatch: a general accuracy benchmark. It is one run on one day, tests only text with yes/no and choice questions, and the canary does not measure reasoning over long text.

## How it works

`jev.py` posts the canary and bag prompts to `https://api.typesafe.ai/v1/systemone` (default model `jev-1.14.0`) and writes `jev_responses.jsonl` and `jev_bags.jsonl`; `compare.py` and `charts.py` build the cross-model tables. Integration evidence: [`jev.py`](https://github.com/markjacksonfishing/decision-model-canary/blob/80b8ae691056713144af6633e19ed4e206c85d75/jev.py).

## Get started

Clone the repository, export the key for the model you want to rerun, then run the smoke test and the sweeps.

```sh
git clone https://github.com/markjacksonfishing/decision-model-canary
cd decision-model-canary
export TYPESAFE_API_KEY=...
python3 jev.py smoke
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results and method: [github.com/markjacksonfishing/decision-model-canary/blob/80b8ae691056713144af6633e19ed4e206c85d75/README.md](https://github.com/markjacksonfishing/decision-model-canary/blob/80b8ae691056713144af6633e19ed4e206c85d75/README.md)
- Raw Jev bag answers: [github.com/markjacksonfishing/decision-model-canary/blob/80b8ae691056713144af6633e19ed4e206c85d75/jev_bags.jsonl](https://github.com/markjacksonfishing/decision-model-canary/blob/80b8ae691056713144af6633e19ed4e206c85d75/jev_bags.jsonl)

## Limits and data handling

One run, one seed, one day; hosted models can change under the same name. No images, structured input or score questions were tested, and Jev and `gpt-6-luna` return probabilities rounded to two decimals. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 80b8ae691056](https://github.com/markjacksonfishing/decision-model-canary/tree/80b8ae691056713144af6633e19ed4e206c85d75). Inspected the README, the repository root (no licence file), `jev.py` and the committed result files at the pinned commit; the tests were not rerun on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
