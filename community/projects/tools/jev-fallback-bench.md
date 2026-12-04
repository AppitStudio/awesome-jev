# jev-fallback-bench by fatgeek (fast model first, smart model as backup: a Jev → Gemini fallback for multiple-choice trivia)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Experiment measuring a trivia answerer that asks Jev first and sends a question to Gemini 3.1 Flash Lite only when Jev is under 0.8 confidence or slower than 0.5 s. On 912 Jeopardy-style clues the README reports Jev alone at 93.2%, Gemini alone at 96.6% and the fallback at 97.0% with a 0.064 s median and about 23% of questions sent to Gemini; it also covers fault injection, OCR on rendered screens and a full screenshot-to-tap loop on a Pixel phone.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/fatgeek/jev-fallback-bench) |
| Maintainer | [fatgeek](https://github.com/fatgeek). Independently curated. |
| Format | Python experiment code + results |
| Requirements | Python 3; a TypeSafe API key (read from the file named by `JEV_KEY_FILE`); an OpenRouter key for the Gemini backup; Tesseract for the OCR runs. |
| License | [MIT](https://github.com/fatgeek/jev-fallback-bench/blob/6c5b3e32ee96bc6ac654777433d6b4630db571d0/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_client.py`](https://github.com/fatgeek/jev-fallback-bench/blob/6c5b3e32ee96bc6ac654777433d6b4630db571d0/src/jev_client.py) at the pinned commit. |

## When to use

- Builders designing a confidence-gated fallback from Jev to a slower model.
- Mismatch: a general accuracy benchmark; one private trivia set.

## How it works

`src/jev_client.py` sends each clue as one `choice` question to TypeSafe's `/systemone` endpoint; `src/trivia_flow.py` applies the confidence and latency thresholds and calls the backup. Integration evidence: [`src/jev_client.py`](https://github.com/fatgeek/jev-fallback-bench/blob/6c5b3e32ee96bc6ac654777433d6b4630db571d0/src/jev_client.py).

## Get started

Install the requirements and run the flow on the bundled sample questions (the main 912-clue set is not published).

```sh
git clone https://github.com/fatgeek/jev-fallback-bench && cd jev-fallback-bench
pip install -r requirements.txt
export JEV_KEY_FILE=/path/to/your/typesafe-key-file
# see the README for running src/trivia_flow.py on data/sample-questions.jsonl
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results: [github.com/fatgeek/jev-fallback-bench/tree/main/results](https://github.com/fatgeek/jev-fallback-bench/tree/main/results)
- Write-up page: [github.com/fatgeek/jev-fallback-bench/blob/main/docs/index.html](https://github.com/fatgeek/jev-fallback-bench/blob/main/docs/index.html)

## Limits and data handling

Questions go to TypeSafe and, for backups, to Google through OpenRouter. The 912-clue set is not published, and some results are marked as reported in the README.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 6c5b3e32ee96](https://github.com/fatgeek/jev-fallback-bench/tree/6c5b3e32ee96bc6ac654777433d6b4630db571d0). Inspected the README, LICENSE and `src/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
