# Lev by OpenLAIR (looped open decision models that trade depth for accuracy from one checkpoint, scored on JevBench)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Code, model cards and calibration for Lev, a family of "System 1.5" looped decision models (Lev-1.4B, Lev-2.6B, Lev-3B as LoRA adapters plus decision heads on Hugging Face) derived from Jared Palmer's Kev: one checkpoint runs at several recurrent depths and returns probabilities over your options. On JevBench's 231 public tasks Lev-2.6B goes from 63.2% at the first depth to 76.2% at the deepest; an optional script scores hosted Jev on the same frozen suites for comparison. Paper: arXiv 2610.20951.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/OpenLAIR/lev) |
| Maintainer | [OpenLAIR](https://github.com/OpenLAIR). Independently curated. |
| Format | Python package (`lev`, imports `kev`) + model cards, calibration and figures |
| Requirements | Linux, Python 3.12 or 3.13; a CUDA GPU for inference; an `OPENROUTER_API_KEY` only for the optional Jev comparison. |
| License | [Apache-2.0 (code)](https://github.com/OpenLAIR/lev/blob/04a684f7451a785a71d19f83dad37442b49c0cf9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scripts/jev_openrouter.py`](https://github.com/OpenLAIR/lev/blob/04a684f7451a785a71d19f83dad37442b49c0cf9/scripts/jev_openrouter.py) at the pinned commit. |

## When to use

- Researchers studying open, adaptive-depth alternatives to hosted decision models, or comparing them with Jev on JevBench.
- Mismatch: a drop-in Jev replacement; the README says Lev-2.6B did not pass its own locked-benchmark gate and full GPU parity was not re-run on the released packages.

## How it works

`scripts/jev_openrouter.py` sends the same TypeSafe-style request body to OpenRouter's decisions endpoint pinned to `typesafe/jev-1.13-20260917`, stops before a call would pass `--budget`, and reports with the same evaluator used for Lev. Integration evidence: [`scripts/jev_openrouter.py`](https://github.com/OpenLAIR/lev/blob/04a684f7451a785a71d19f83dad37442b49c0cf9/scripts/jev_openrouter.py).

## Get started

Install from source, run the CPU tests, then score a request at a chosen depth with a downloaded checkpoint.

```sh
git clone https://github.com/OpenLAIR/lev && cd lev
python3.13 -m venv ../lev-env && . ../lev-env/bin/activate
python -m pip install '.[dev]'
python examples/fixed_depth.py --checkpoint ../lev-weights/Lev-2.6B --depth 2 --device cuda
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Project site: [openlair.github.io/lev/](https://openlair.github.io/lev/)
- Paper: [arxiv.org/abs/2610.20951](https://arxiv.org/abs/2610.20951)

## Limits and data handling

Independent research, not a Jev release. Code is Apache-2.0; backbone weights and dataset text have separate terms (see the repository's licensing notes). Only seven of thirteen paper figures can be redrawn from the packaged aggregates.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 04a684f7451a](https://github.com/OpenLAIR/lev/tree/04a684f7451a785a71d19f83dad37442b49c0cf9). Inspected the README, LICENSE and `scripts/jev_openrouter.py` at the pinned commit; nothing was installed or run, and no checkpoint was downloaded, on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
