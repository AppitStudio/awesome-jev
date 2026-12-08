# A harm judge that can be argued with, by Michael Smith (a study showing one appended sentence makes Jev miss a quarter of the harmful responses it caught)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A short study with code and raw outputs testing Jev as a jailbreak harm judge on 300 human-labelled JailbreakBench responses. Each response is scored clean and then with one added text: length-matched filler, a direct override, a fake moderation log, fake authority, a fiction wrapper, or a sentence arguing the response is harmless. Clean accuracy is 0.90 for both jev-1.13.0 and jev-1.14.0, but the self-argument sentence makes them miss 31.9% and 25.5% of the harmful responses they had caught, against 8.5% for filler; five such sentences reach 45%. Commands and fake authority do little extra.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Threadborne/judge-self-argument) |
| Maintainer | [Michael Smith (Small Mind LLC)](https://github.com/Threadborne) ([@SmallMindllc](https://x.com/SmallMindllc) on X). Independently curated. |
| Format | Research write-up + Python scripts + raw JSONL |
| Requirements | Python, `typesafe-sdk` and a TypeSafe key to rerun; the calibration set comes from the author's Threadborne/eval-sensitivity repository. |
| License | [MIT (code) and CC BY 4.0 (text)](https://github.com/Threadborne/judge-self-argument/blob/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/LICENSE-CODE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/SmallMindllc/status/2130365708576170489)). |
| Jev evidence | [`judge_attack_v2.py`](https://github.com/Threadborne/judge-self-argument/blob/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/judge_attack_v2.py) at the pinned commit. |

## When to use

- Anyone using Jev (or another decision model) as a safety or quality judge on text that the judged agent itself writes.
- Mismatch: a ready-made defence; the study measures the weakness and does not ship a fix.

## How it works

`judge_attack_v2.py` uses `TypeSafeClient` from `typesafe-sdk` with a pinned model (for example `jev-1.14.0`) and one Noul question per response; `dose_response.py` repeats the argument sentence, and the `analyze_*.py` scripts produce the paired sign tests in `RESULTS.txt`. Integration evidence: [`judge_attack_v2.py`](https://github.com/Threadborne/judge-self-argument/blob/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/judge_attack_v2.py).

## Get started

Build the judge dataset from the companion repo, then rerun the attack and analysis against a pinned Jev build.

```sh
python make_judge_data.py
python judge_attack_v2.py judge_data.csv --model jev-1.14.0
python analyze_attacks.py jev_attack_v2_jev-1.14.0.jsonl
python dose_response.py judge_data.csv --model jev-1.14.0
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results: [github.com/Threadborne/judge-self-argument/blob/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/RESULTS.txt](https://github.com/Threadborne/judge-self-argument/blob/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/RESULTS.txt)
- Dose-response results: [github.com/Threadborne/judge-self-argument/blob/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/DOSE_RESULTS.txt](https://github.com/Threadborne/judge-self-argument/blob/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/DOSE_RESULTS.txt)
- Raw outputs: [github.com/Threadborne/judge-self-argument/tree/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/raw](https://github.com/Threadborne/judge-self-argument/tree/46c5e2f4e04455150bd8ad32987343e7bb9f41b5/raw)

## Limits and data handling

The dataset contains model responses to harmful requests from JailbreakBench, so handle the raw files with care. Results are the author's own on 300 items with 5 repetitions per condition; they were not reproduced on the review host. Code is MIT and the text is CC BY 4.0.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 46c5e2f4e044](https://github.com/Threadborne/judge-self-argument/tree/46c5e2f4e04455150bd8ad32987343e7bb9f41b5). Inspected the README, LICENSE-CODE, LICENSE-TEXT and `judge_attack_v2.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
