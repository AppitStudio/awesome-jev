# Screening candidates Jev cookbook by Sam Rogers (recipe that checks each candidate claim against evidence and hands a reviewer a worksheet; nothing rejects anyone)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Cookbook, notebook and script that screen job candidates against a posting without letting a model decide. Jev answers narrow questions about one claim and one passage at a time (Noul, Choice and Score, plus image and box questions); code handles attribution, dates, weights and routing; and each candidate gets a worksheet that opens with one question per open requirement for a person to decide. The write-up documents reliability failures found in two red-team passes, such as quality words read literally, a reference letter read as an instruction and team credit counted against individuals, and the fix for each. Test candidates are invented. Built by Sam Rogers as his application to TypeSafe's Developer Educator role.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/snapsynapse/screening-candidates-jev-cookbook) |
| Maintainer | [Sam Rogers (snapsynapse)](https://github.com/snapsynapse). Independently curated. |
| Format | Python script + Jupyter notebook + recipe (`typesafe-sdk`) |
| Requirements | Python 3; `pip install -r requirements.txt`; a TypeSafe API key only for live runs (replay mode needs none). |
| License | [MIT](https://github.com/snapsynapse/screening-candidates-jev-cookbook/blob/a2f75735de215aafa513982f2bde8b5194e63036/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`screening_candidates.py`](https://github.com/snapsynapse/screening-candidates-jev-cookbook/blob/a2f75735de215aafa513982f2bde8b5194e63036/screening_candidates.py) at the pinned commit. |

## When to use

- Builders designing evidence-first, human-decided screening or review workflows.
- Mismatch: automated hiring decisions; the design deliberately keeps a person deciding.

## How it works

`screening_candidates.py` builds the questions with `typesafe_sdk` (`Noul`, `Choice`, `Score`, `Image`, `Box`) against `jev-1.14.0`; `COOKSAFE_REPLAY=1` replays the saved answers in `screening_candidates_cache.json`. Integration evidence: [`screening_candidates.py`](https://github.com/snapsynapse/screening-candidates-jev-cookbook/blob/a2f75735de215aafa513982f2bde8b5194e63036/screening_candidates.py).

## Get started

Replay the saved answers without a key, then read the recipe.

```sh
git clone https://github.com/snapsynapse/screening-candidates-jev-cookbook && cd screening-candidates-jev-cookbook
pip install -r requirements.txt
COOKSAFE_REPLAY=1 python screening_candidates.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Recipe: [github.com/snapsynapse/screening-candidates-jev-cookbook/blob/main/screening_candidates.md](https://github.com/snapsynapse/screening-candidates-jev-cookbook/blob/main/screening_candidates.md)
- Write-up: [sam-rogers.com/screening-candidates-jev-cookbook](https://sam-rogers.com/screening-candidates-jev-cookbook)

## Limits and data handling

Live runs send claims and evidence to TypeSafe. Hiring is a sensitive use: the README notes that work behind a firewall cannot be verified automatically and shows as evidence coverage, not ability.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit a2f75735de21](https://github.com/snapsynapse/screening-candidates-jev-cookbook/tree/a2f75735de215aafa513982f2bde8b5194e63036). Inspected the README, LICENSE and `screening_candidates.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
