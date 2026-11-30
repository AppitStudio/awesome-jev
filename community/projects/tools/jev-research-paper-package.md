# Jev research paper package by Jev Engineering (manuscript draft and reproducible evidence on improving Jev entity-matching and relation decisions)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Draft research paper with its full evidence: a frozen protocol, prompts, raw requests and responses, predictions, calibration and tables for a study of question formulations on `jev-1.13`. On 413 held-out DBLP-ACM pairs macro-F1 rose from 0.9605 to 0.9859 (false merges from eight to two); on 339 SciFact relation examples the improvement was not resolved. All 3,644 predictions can be replayed offline byte for byte from saved responses, without a key; DSPy comparisons and earlier work are kept as labelled background. Not yet peer reviewed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Jev-Engineering/paper-package) |
| Maintainer | [Jev Engineering](https://github.com/Jev-Engineering) (CompleteTech LLC). Independently curated. |
| Format | Python 3.12 research package (manuscript, evidence, offline verifier) |
| Requirements | Python 3.12 and NumPy for offline replay; network once to download the public datasets; a TypeSafe key only for fresh calls. |
| License | [AGPL-3.0-only (original code); no reuse licence for the research writing](https://github.com/Jev-Engineering/paper-package/blob/53ab3d48467d1dfa3eacf8e360aa6d73cc4a0abc/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`reproduction/pgc/decision/jev_real.py`](https://github.com/Jev-Engineering/paper-package/blob/53ab3d48467d1dfa3eacf8e360aa6d73cc4a0abc/reproduction/pgc/decision/jev_real.py) at the pinned commit. |

## When to use

- Researchers who want an auditable, replayable example of measuring prompt changes on Jev.
- Mismatch: general claims about Jev accuracy; results cover one split per task.

## How it works

`reproduction/pgc/decision/jev_real.py` posts entity-matching and relation questions to `https://api.typesafe.ai/v1/systemone` with `jev-1.13.0`; the verifier replays saved responses with networking disabled. Integration evidence: [`reproduction/pgc/decision/jev_real.py`](https://github.com/Jev-Engineering/paper-package/blob/53ab3d48467d1dfa3eacf8e360aa6d73cc4a0abc/reproduction/pgc/decision/jev_real.py).

## Get started

Create an environment outside the package, install the Jev requirements, download the datasets and run the offline replay.

```sh
git clone https://github.com/Jev-Engineering/paper-package && cd paper-package
python3.12 -m venv ../jev-paper-venv && ../jev-paper-venv/bin/pip install -r reproduction/requirements-jev.txt
../jev-paper-venv/bin/python -B scripts/download_datasets.py
../jev-paper-venv/bin/python -B scripts/verify_package.py --replay
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Manuscript draft: [github.com/Jev-Engineering/paper-package/blob/main/manuscript/paper.md](https://github.com/Jev-Engineering/paper-package/blob/main/manuscript/paper.md)

## Limits and data handling

Draft, not peer reviewed; API costs are estimates. The AGPL grant covers only original code: manuscript text, saved responses and third-party datasets keep their own rights. The README's commands are written for Windows PowerShell.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 53ab3d48467d](https://github.com/Jev-Engineering/paper-package/tree/53ab3d48467d1dfa3eacf8e360aa6d73cc4a0abc). Inspected the README, LICENSE and `reproduction/pgc/decision/jev_real.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
