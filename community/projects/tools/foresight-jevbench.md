# Foresight × Jev jevbench by Rohan-Anne (harness that tests whether a technique cuts Jev web-agent calls and tokens without losing accuracy)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Team harness for measuring Jev's overhead as a web agent: `./jb compare my_technique` runs your technique and plain Jev on the same recorded Mind2Web steps and prints calls, input tokens and accuracy checked automatically against what the human did, with no judge, live sites or browser. Two worked examples skip Jev calls (memory replay) or shrink Jev's input (pruning actions). It can also run the full Mind2Web test splits with the official scoring and print Jev next to the paper's published results.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Rohan-Anne/foresight-jev) |
| Maintainer | [Rohan-Anne](https://github.com/Rohan-Anne). Independently curated. |
| Format | Python harness + CLI (`jb`) |
| Requirements | Python 3.12 and uv; a TypeSafe API key; local Ollama with `gemma3:4b` as the text helper; about 1.5 GB for the Mind2Web data. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jevbench/config.py`](https://github.com/Rohan-Anne/foresight-jev/blob/dc978db9fafe3258b0a5ebb0155140fdda4d5dc4/jevbench/config.py) at the pinned commit. |

## When to use

- Researchers testing ways to make a Jev browser agent cheaper on a fixed, offline benchmark.
- Mismatch: live browsing; it replays recorded steps.

## How it works

`jevbench/config.py` points the pinned, unmodified `browser-use/jev-ultrafast` agent at `https://api.typesafe.ai` (or a free mock backend for plumbing checks), and `jevbench/campaign.py` records the model, calls and tokens for each run. Integration evidence: [`jevbench/config.py`](https://github.com/Rohan-Anne/foresight-jev/blob/dc978db9fafe3258b0a5ebb0155140fdda4d5dc4/jevbench/config.py).

## Get started

Run the setup script, add your key, then compare a technique against plain Jev.

```sh
git clone https://github.com/Rohan-Anne/foresight-jev && cd foresight-jev
bash scripts/setup.sh
ollama pull gemma3:4b
./jb doctor
./jb compare my_technique --backend mock --tasks 3
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Techniques guide: [github.com/Rohan-Anne/foresight-jev/blob/main/docs/TECHNIQUES.md](https://github.com/Rohan-Anne/foresight-jev/blob/main/docs/TECHNIQUES.md)
- Methodology: [github.com/Rohan-Anne/foresight-jev/blob/main/docs/METHODOLOGY.md](https://github.com/Rohan-Anne/foresight-jev/blob/main/docs/METHODOLOGY.md)

## Limits and data handling

Page content from the Mind2Web data goes to TypeSafe in real runs (a default compare is about 450 Jev calls). Numbers are the team's own runs. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit dc978db9fafe](https://github.com/Rohan-Anne/foresight-jev/tree/dc978db9fafe3258b0a5ebb0155140fdda4d5dc4). Inspected the README, licence status (no licence file) and `jevbench/config.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
