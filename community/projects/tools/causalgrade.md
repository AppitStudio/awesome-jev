# CausalGrade by ArcheCausal (research code that ranks candidate causal graphs with Jev's judgment of each directed edge)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Python research package for the CausalGrade preprint (arXiv 2610.40692). Given observations and several candidate causal graphs (for example from PC, GES, DirectLiNGAM, NOTEARS and CDFM), it combines statistical diagnostics and CDFM edge probabilities into evidence and asks Jev to judge each directed edge once. The resulting judgment matrix `Q` scores every candidate, giving credit for both included and omitted edges. Scoring with an existing `Q` runs offline; computing `Q` needs the CDFM checkpoint, a CUDA build of PyTorch and a TypeSafe key. The README reports hit rates on synthetic, Light, Sachs and Tennessee Eastman benchmarks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ArcheCausal/CausalGrade) |
| Maintainer | [ArcheCausal](https://github.com/ArcheCausal) (Jiangming Zhong et al.). Independently curated. |
| Format | Python package (`pip install .`, inference extra) |
| Requirements | Python 3.11+; for computing `Q`: a CUDA build of PyTorch, the CDFM checkpoint from Hugging Face and a TypeSafe API key. |
| License | [Apache-2.0](https://github.com/ArcheCausal/CausalGrade/blob/9fd79f3dc2c15f2cdc7be7b850ac21b5aa63a47a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/causalgrade/_jev.py`](https://github.com/ArcheCausal/CausalGrade/blob/9fd79f3dc2c15f2cdc7be7b850ac21b5aa63a47a/src/causalgrade/_jev.py) at the pinned commit. |

## When to use

- Researchers comparing causal-discovery outputs who want an evidence-guided way to pick among candidate graphs.
- Mismatch: production causal inference; this is research code for a preprint.

## How it works

`src/causalgrade/_jev.py` posts the per-edge evidence with typed questions to `https://api.typesafe.ai/v1/systemone` using `jev-1.13.0`; `score_candidates` then scores the candidate adjacency matrices against `Q` locally. Integration evidence: [`src/causalgrade/_jev.py`](https://github.com/ArcheCausal/CausalGrade/blob/9fd79f3dc2c15f2cdc7be7b850ac21b5aa63a47a/src/causalgrade/_jev.py).

## Get started

Score candidates offline from an existing `Q`, or compute `Q` from your observations.

```sh
git clone https://github.com/ArcheCausal/CausalGrade && cd CausalGrade
python -m pip install ".[inference]"
hf download DMIRLAB/CDFM config.json model.safetensors --local-dir ./cdfm-checkpoint
export TYPESAFE_API_KEY=...
# then in Python: Q = judge_edges(data, checkpoint="cdfm-checkpoint"); score_candidates(candidates, Q)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Preprint: [arxiv.org/abs/2610.40692](https://arxiv.org/abs/2610.40692)
- Benchmark table: [github.com/ArcheCausal/CausalGrade#benchmark-results](https://github.com/ArcheCausal/CausalGrade#benchmark-results)

## Limits and data handling

Variable names and statistical summaries of your data go to TypeSafe when `Q` is computed. Benchmark numbers are the authors' own, from an unpublished manuscript.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 9fd79f3dc2c1](https://github.com/ArcheCausal/CausalGrade/tree/9fd79f3dc2c15f2cdc7be7b850ac21b5aa63a47a). Inspected the README, LICENSE and `src/causalgrade/_jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
