# AAS-AI-Lint by Moritz Dorn (linter for Asset Administration Shell submodels that asks Jev or another System One model typed questions about each element)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

AI linter for Industry 4.0 Asset Administration Shell (AAS) submodels and submodel templates. Each known modelling error is a question set (yes/no, choice, score) asked about every candidate element, after the submodel is turned into a question-specific view; the answers are combined into a likelihood for the error. Works with TypeSafe Jev or a local Strands Decider server, and ships a labelled evaluation dataset, benchmark rules and a local web GUI.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Moritz-Dorn/AAS-AI-Lint) |
| Maintainer | [Moritz Dorn (Moritz-Dorn)](https://github.com/Moritz-Dorn). Independently curated. |
| Format | Python CLI + local web GUI |
| Requirements | Python 3.11+; a TypeSafe API key for Jev, or a local `strands-decider serve`. |
| License | [EUPL-1.2](https://github.com/Moritz-Dorn/AAS-AI-Lint/blob/1db1129567911b82cbb4ab0f927e0b3a5ca21d7f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`aaslint/decider.py`](https://github.com/Moritz-Dorn/AAS-AI-Lint/blob/1db1129567911b82cbb4ab0f927e0b3a5ca21d7f/aaslint/decider.py) at the pinned commit. |

## When to use

- Engineers authoring AAS submodels who want a second check for common modelling errors.
- Mismatch: AAS validity checking; this flags likely modelling errors, not schema violations.

## How it works

`aaslint/decider.py` is the `/v1/systemone` client; with `--decider-url https://api.typesafe.ai --decider-model jev-latest` it uses `typesafe_sdk.TypeSafeClient` and `TYPESAFE_API_KEY`. Integration evidence: [`aaslint/decider.py`](https://github.com/Moritz-Dorn/AAS-AI-Lint/blob/1db1129567911b82cbb4ab0f927e0b3a5ca21d7f/aaslint/decider.py).

## Get started

Install in editable mode and lint a submodel against Jev.

```sh
git clone https://github.com/Moritz-Dorn/AAS-AI-Lint && cd AAS-AI-Lint
pip install -e .
export TYPESAFE_API_KEY=...
aaslint path/to/model.json --decider-url https://api.typesafe.ai --decider-model jev-latest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Question sets: [github.com/Moritz-Dorn/AAS-AI-Lint/blob/main/questions.md](https://github.com/Moritz-Dorn/AAS-AI-Lint/blob/main/questions.md)
- Evaluation dataset and results: [github.com/Moritz-Dorn/AAS-AI-Lint/blob/main/eval_dataset.md](https://github.com/Moritz-Dorn/AAS-AI-Lint/blob/main/eval_dataset.md)

## Limits and data handling

Views of your submodel elements go to TypeSafe when Jev is the decider; a local decider keeps them on your machine. Results come from the project's own labelled dataset.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 1db112956791](https://github.com/Moritz-Dorn/AAS-AI-Lint/tree/1db1129567911b82cbb4ab0f927e0b3a5ca21d7f). Inspected the README, LICENSE and `aaslint/decider.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
