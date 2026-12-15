# Jev draws the logo by jonathanmelian (Jev finds the hidden TypeSafe logo, traces it pixel by pixel, then fails to find it again from its own sketch)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A small, honest vision experiment. Jev finds the logo from a text description in all five puzzle positions, then traces it one pixel at a time (Noul colour checks plus breadth-first search). Given only its own 244-point sketch as the clue, the search went 0 for 5. An offline replay page uses the recorded answers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jonathanmelian/jev-draw) |
| Maintainer | [jonathanmelian](https://github.com/jonathanmelian). Independently curated. |
| Format | Python scripts with an offline HTML replay |
| Requirements | Python 3.11+ and Pillow. Replay needs no key; fresh runs need `TYPESAFE_API_KEY` and hundreds of calls. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`client.py`](https://github.com/jonathanmelian/jev-draw/blob/905c2a9a668c01674e34471d20b09290f521cadb/client.py) at the pinned commit. |

## When to use

- You want a worked example of using Jev's per-image Noul questions for fine-grained visual checks, with a documented failure.
- Mismatch: a practical logo-finding tool; it is one puzzle and one author's experiment.

## How it works

`client.py` posts batches of up to 30 Base64 PNG cards to TypeSafe's System One API (`api.typesafe.ai/v1/systemone`); each question points at its own image. `calls.py` caches every request by hash so the replay and scoring are reproducible offline. Integration evidence: [`client.py`](https://github.com/jonathanmelian/jev-draw/blob/905c2a9a668c01674e34471d20b09290f521cadb/client.py).

## Get started

Score and replay the recordings without a key; add `--live --folder new-run` only for a fresh, billable run.

```sh
git clone https://github.com/jonathanmelian/jev-draw.git
cd jev-draw
python -m pip install -r requirements.txt
python -m unittest -v
python score.py
python viewer.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- 20-second video: [github.com/jonathanmelian/jev-draw/raw/905c2a9a668c01674e34471d20b09290f521cadb/demo.mp4](https://github.com/jonathanmelian/jev-draw/raw/905c2a9a668c01674e34471d20b09290f521cadb/demo.mp4)
- Companion text-only search: [github.com/jonathanmelian/jev-disappearing-logo](https://github.com/jonathanmelian/jev-disappearing-logo)
- Original challenge post: [x.com/prodnotgod/status/2132626327610278035](https://x.com/prodnotgod/status/2132626327610278035)

## Limits and data handling

Results are the author's recorded runs on one puzzle (five shifted positions). Fresh runs cost money: the first search takes up to 300 calls. No LICENSE file, so the code is readable but not open-source licensed.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 905c2a9a668c](https://github.com/jonathanmelian/jev-draw/tree/905c2a9a668c01674e34471d20b09290f521cadb). Inspected the README, LICENSE status and `client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
