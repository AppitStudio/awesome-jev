# Knowing is not using (study: Jev recalls everyday facts but often fails to combine them into a decision; method, data and reproduction code)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code, complete data and results for an article submitted to Knowledge-Based Systems: Jev recalled every everyday fact it was probed on, but chose near chance when the facts had to be combined, and planned well once code wrote each option's outcome into the state. Gemini at several thinking levels, and a few LLMs on one bank, are comparison points. Results reproduce offline in about a minute.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ComplexSystemsIntelligence/knowing-is-not-using) |
| Maintainer | [ComplexSystemsIntelligence](https://github.com/ComplexSystemsIntelligence) (B. Nagy, Z. Süle, J. Abonyi). Independently curated. |
| Format | Python package `kinu` + notebook + docs site |
| Requirements | Python; `pip install -e .`. Reproducing results needs no key; new runs need a Vercel AI Gateway key (`AI_GATEWAY_API_KEY`) for Jev and provider keys for comparisons. |
| License | [MIT (code); data CC BY 4.0](https://github.com/ComplexSystemsIntelligence/knowing-is-not-using/blob/4b20b67dac9c619fa17395e28e16991ac68d509f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/kinu/clients.py`](https://github.com/ComplexSystemsIntelligence/knowing-is-not-using/blob/4b20b67dac9c619fa17395e28e16991ac68d509f/src/kinu/clients.py) at the pinned commit. |

## When to use

- You are deciding how much reasoning to leave to Jev versus your own code, and want evidence on where it breaks.
- Mismatch: if you need a library for production calls; this is research code.

## How it works

`kinu.clients` sends each state and typed questions to Jev through Vercel AI Gateway's `/v1/evaluate` (`typesafe-ai/jev`); the analysis modules rebuild every table and figure from the 35,090 logged answers. Integration evidence: [`src/kinu/clients.py`](https://github.com/ComplexSystemsIntelligence/knowing-is-not-using/blob/4b20b67dac9c619fa17395e28e16991ac68d509f/src/kinu/clients.py).

## Get started

Clone, install, and reproduce every result without calling a model.

```sh
git clone https://github.com/ComplexSystemsIntelligence/knowing-is-not-using
cd knowing-is-not-using
pip install -e .
python tools/reproduce_results.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Documentation and results: [complexsystemsintelligence.github.io/knowing-is-not-using](https://complexsystemsintelligence.github.io/knowing-is-not-using)
- Notebook: [github.com/ComplexSystemsIntelligence/knowing-is-not-using/blob/4b20b67dac9c619fa17395e28e16991ac68d509f/notebooks/knowing_is_not_using.ipynb](https://github.com/ComplexSystemsIntelligence/knowing-is-not-using/blob/4b20b67dac9c619fa17395e28e16991ac68d509f/notebooks/knowing_is_not_using.ipynb)

## Limits and data handling

Findings and statistics are the authors' (submitted, not yet peer-reviewed at review time) and were not re-run by this catalog. New model runs go through Vercel AI Gateway and other providers and incur charges.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 4b20b67dac9c](https://github.com/ComplexSystemsIntelligence/knowing-is-not-using/tree/4b20b67dac9c619fa17395e28e16991ac68d509f). Inspected the README, LICENSE and `src/kinu/` at the pinned commit; the reproduction script was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
