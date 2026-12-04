# Jev Morning Case Triage by cras-py (a support-case triage pipeline: nine Jev questions per case, code routes, Jev checks the drafts)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Each morning the pipeline reads a CSV of support cases, asks Jev nine typed questions per case in one request, routes every case through a Python truth table into five priority piles, drafts replies for routine cases from a reply guide, and has a second Jev request check each draft before it is saved. The README reports a 1,000-case run with charts.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cras-py/jev-learn) |
| Maintainer | [cras-py](https://github.com/cras-py). Independently curated. |
| Format | Python scripts (standard library only) |
| Requirements | Python 3 and a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`questions.py`](https://github.com/cras-py/jev-learn/blob/c4bfb0a06836089023f2db4c0933b044fd98ec74/questions.py) at the pinned commit. |

## When to use

- Support teams prototyping morning queue triage where Jev judges and code decides.
- Mismatch: a helpdesk integration; input is a CSV.

## How it works

`questions.py` defines the nine questions and pins `jev-1.14.0`; `triage.py` sends them to `https://api.typesafe.ai/v1/systemone` and applies the truth table, and the drafter's QA pass is a second Jev call. Integration evidence: [`questions.py`](https://github.com/cras-py/jev-learn/blob/c4bfb0a06836089023f2db4c0933b044fd98ec74/questions.py).

## Get started

Set the key and run the triage on the sample cases.

```sh
git clone https://github.com/cras-py/jev-learn && cd jev-learn
cp .env.example .env   # TYPESAFE_API_KEY=...
python3 triage.py --ids CASE-001 CASE-002 --out output_probe
python3 triage.py --csv cases.csv --out output --workers 16
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Signal chart from the 1,000-case run: [github.com/cras-py/jev-learn/blob/c4bfb0a06836089023f2db4c0933b044fd98ec74/docs/charts/jev_signals.svg](https://github.com/cras-py/jev-learn/blob/c4bfb0a06836089023f2db4c0933b044fd98ec74/docs/charts/jev_signals.svg)

## Limits and data handling

Case text goes to TypeSafe. The 1,000-case results are the author's own run on sample data. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit c4bfb0a06836](https://github.com/cras-py/jev-learn/tree/c4bfb0a06836089023f2db4c0933b044fd98ec74). Inspected the README, licence status (no licence file) and `questions.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
