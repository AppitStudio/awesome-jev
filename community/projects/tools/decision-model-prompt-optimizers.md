# Prompt Optimization for Decision Models by BjBodner (code and data for a paper that runs ten prompt optimizers against Jev 1.14 on five intent datasets)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code and data for the paper "Prompt Optimization for Decision Models". Ten open prompt optimizers (GEPA, TextGrad, MIPROv2, ProTeGi, SAMMO and others) rewrite the instruction and option descriptions that Jev 1.14 sees, on MTOP, Banking77, CLINC150, MASSIVE and MetaTool, all from the same starting descriptions and with a $3 search cap. It ships every final description set, per-item held-out scores, a ten-point checklist for optimizing decision-model prompts, and scripts that reproduce the paper's numbers offline.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/BjBodner/decision-model-prompt-optimizers) |
| Maintainer | [BjBodner](https://github.com/BjBodner). Independently curated. |
| Format | Python research code and published run data |
| Requirements | Python 3.12 (separate environments for some optimizers). `OPENROUTER_API_KEY` and the Claude Code CLI only for new optimization runs; the dry run and the paper scripts need no keys. |
| License | [MIT](https://github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decision_opt/decision_model.py`](https://github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/decision_opt/decision_model.py) at the pinned commit. |

## When to use

- Builders tuning the instruction and option descriptions of a Jev Choice question who want evidence on which optimizer to try and a checklist for running it fairly.
- Mismatch: generative-LLM prompt tuning; the setup is specific to option-picking decision models.

## How it works

`decision_opt/decision_model.py` sends each request to OpenRouter's System One endpoint with `typesafe/jev-1.14`, provider fallbacks disabled, and rejects any response not served by the dated Jev pin; the shared scorer shuffles option order per item, caches requests and enforces the spend cap. Final sets are also scored unchanged on Gemini Decision 1 and pplx-decider to test transfer. Integration evidence: [`decision_opt/decision_model.py`](https://github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/decision_opt/decision_model.py).

## Get started

Run the offline dry run, then reproduce the paper's tables from the shipped data.

```sh
git clone https://github.com/BjBodner/decision-model-prompt-optimizers.git
cd decision-model-prompt-optimizers
python -m venv .venv && .venv/bin/pip install -r requirements/core.txt
DOPT_DRY=1 .venv/bin/python tests/run_dry.py
cd paper && ../.venv/bin/python stats.py && ../.venv/bin/python check_reproduce.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Ten-point checklist and settings: [github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/README.md](https://github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/README.md)
- Search spend per run: [github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/data/costs.json](https://github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/data/costs.json)
- Paper reproduction check: [github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/paper/check_reproduce.py](https://github.com/BjBodner/decision-model-prompt-optimizers/blob/241b20d18baaaf6162b71c94ba36a97b713e09a0/paper/check_reproduce.py)

## Limits and data handling

One author's study; the request texts are not shipped and must be rebuilt from the public datasets (hash-checked). New runs send dataset texts to OpenRouter (Jev) and use Claude Sonnet as the optimizer LLM. Code is MIT; data files keep their source datasets' licences (MTOP-derived files are CC BY-SA 4.0).

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 241b20d18baa](https://github.com/BjBodner/decision-model-prompt-optimizers/tree/241b20d18baaaf6162b71c94ba36a97b713e09a0). Inspected the README, LICENSE status and `decision_opt/decision_model.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
