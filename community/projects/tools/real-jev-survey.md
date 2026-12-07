# Jev-Like Models in Decision Systems by OmniAI Lab, CUHK-Shenzhen (a survey of Jev and Jev-like decision models plus the JevLimit benchmark)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A survey paper and companion site from CUHK-Shenzhen and co-authors on decision models: how Jev and Jev-like models evolved, their architectures, training, inference, reliability and roles in agent systems, with all 316 references organised by topic. It introduces the JevLimit benchmark of grounded choices and agent-workflow judgments, with complete results for 60 configurations (Jev 1.14 and 1.13 among them) and 48 configurations on external benchmarks, plus CSV exports. A research resource; it ships no client or server.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV) |
| Maintainer | [OmniAI Lab, CUHK-Shenzhen](https://github.com/OmniAI-Lab-CUHKSZ). Independently curated. |
| Format | Survey paper (PDF) + benchmark results and docs |
| Requirements | None to read; reproducing results needs the benchmark data and the models' own APIs. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`docs/jevlimit-results.md`](https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV/blob/5f17dbaf32bbf60dd3e6f5f65684acf4e1cdc71d/docs/jevlimit-results.md) at the pinned commit. |

## When to use

- Researchers and builders who want an overview of decision models and how Jev compares on agent-workflow judgments.
- Mismatch: anyone looking for code to run; this is a paper and results collection.

## How it works

`docs/jevlimit-results.md` reproduces main-paper Table 3, including rows for Jev 1.14 and Jev 1.13 next to other decision models; `docs/models.md` and `docs/workflows.md` cover architectures and agent roles. Integration evidence: [`docs/jevlimit-results.md`](https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV/blob/5f17dbaf32bbf60dd3e6f5f65684acf4e1cdc71d/docs/jevlimit-results.md).

## Get started

Read the paper or the project site, then browse the benchmark tables and CSV exports.

```sh
git clone https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV.git
open REAL_JEV/Jev-Like_Models_and_Decision_Systems_A_Survey.pdf
ls REAL_JEV/docs/results   # CSV exports
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Project site: [omniai-lab-cuhksz.github.io/REAL_JEV/](https://omniai-lab-cuhksz.github.io/REAL_JEV/)
- External benchmark results: [github.com/OmniAI-Lab-CUHKSZ/REAL_JEV/blob/5f17dbaf32bbf60dd3e6f5f65684acf4e1cdc71d/docs/external-benchmarks.md](https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV/blob/5f17dbaf32bbf60dd3e6f5f65684acf4e1cdc71d/docs/external-benchmarks.md)

## Limits and data handling

Benchmark scores are the authors' reported results at the time of the paper. No licence file, so reuse rights for the text and data are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 5f17dbaf32bb](https://github.com/OmniAI-Lab-CUHKSZ/REAL_JEV/tree/5f17dbaf32bbf60dd3e6f5f65684acf4e1cdc71d). Inspected the README, the repository root (no licence file) and `docs/jevlimit-results.md` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
