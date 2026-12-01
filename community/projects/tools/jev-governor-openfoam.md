# jevGovernor by Stefano Cassola (OpenFOAM function object and sidecar that adjusts under-relaxation factors during SIMPLE and PIMPLE runs, using offline rules or Jev, plus the study that tested it)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

CFD tool and study. An OpenFOAM function object writes solver state each step, and a Python sidecar adjusts the under-relaxation factors of steady SIMPLE-family runs and the outer loop of transient PIMPLE runs, using offline rules by default or Jev as the judge. The included study compares runtime control with fixed factors, a rule-based twin and a reinforcement-learning policy over 22 steady and 16 transient conditions plus 7 production-size runs. Its honest summary: runtime control makes a run insensitive to a badly chosen factor but does not beat the best fixed factor. Not the listed roma-vibe/jev-governor.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/stefanoCassola/jev-governor) |
| Maintainer | [stefanoCassola](https://github.com/stefanoCassola). Independently curated. |
| Format | OpenFOAM function object plus Python sidecar (pip) |
| Requirements | OpenFOAM; Python; a TypeSafe API key only for the `jev` backend (rules need none). |
| License | [GPL-3.0-or-later (code); CC BY 4.0 (results)](https://github.com/stefanoCassola/jev-governor/blob/7d8d7544ce6cb7d5920ad2c22fa891cd5a4d338f/LICENSING.md) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`governor/python/jev_governor/judges.py`](https://github.com/stefanoCassola/jev-governor/blob/7d8d7544ce6cb7d5920ad2c22fa891cd5a4d338f/governor/python/jev_governor/judges.py) at the pinned commit. |

## When to use

- CFD users tired of tuning relaxation factors by hand, and researchers comparing LLM, rule and RL controllers.
- Mismatch: speed-ups over a well-tuned fixed factor; the study found none.

## How it works

`governor/python/jev_governor/judges.py` sends the solver-state summary to Jev (`jev-1.13.0` by default, through the TypeSafe SDK) with retries and backoff; if the key is missing or rejected the run continues ungoverned and says so. Integration evidence: [`governor/python/jev_governor/judges.py`](https://github.com/stefanoCassola/jev-governor/blob/7d8d7544ce6cb7d5920ad2c22fa891cd5a4d338f/governor/python/jev_governor/judges.py).

## Get started

Install the sidecar with the Jev extra, check the key, then follow the tutorial.

```sh
pip install "jev-governor[jev] @ git+https://github.com/stefanoCassola/jev-governor#subdirectory=governor"
export TYPESAFE_API_KEY=...
jev-governor check
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Study and audit: [github.com/stefanoCassola/jev-governor/blob/main/study/README.md](https://github.com/stefanoCassola/jev-governor/blob/main/study/README.md)

## Limits and data handling

Solver-state summaries go to TypeSafe with the `jev` backend. The Pawar & Maulik case is not redistributed.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 7d8d7544ce6c](https://github.com/stefanoCassola/jev-governor/tree/7d8d7544ce6cb7d5920ad2c22fa891cd5a4d338f). Inspected the README, LICENSE and `governor/python/jev_governor/judges.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
