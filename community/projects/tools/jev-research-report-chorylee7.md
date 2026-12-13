# JEV Research Report by Chorylee7 (bilingual analysis of TypeSafe Jev's claims and open-source alternatives, with an eval harness)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A Chinese/English research report on what Jev is, how the vendor's speed and cost claims compare with independent tests, and which open-source decision models are real alternatives, with evidence grades on every claim, a selection guide and risk notes. It ships a zero-dependency eval harness for running Jev (or a mock, or optionally Laya) on your own JSONL samples with abstention, auto-handle accuracy, calibration (ECE), flip-rate, cost and latency metrics. CC BY 4.0.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Chorylee7/JEV) |
| Maintainer | [Chorylee7](https://github.com/Chorylee7). Independently curated. |
| Format | Markdown report (Chinese + English) + Python eval harness |
| Requirements | Reading needs nothing. The harness needs Python 3.10+ (standard library only) and `TYPESAFE_API_KEY` for live Jev runs; `--provider mock` runs offline. |
| License | [CC BY 4.0](https://github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`eval/jev_client.py`](https://github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/eval/jev_client.py) at the pinned commit. |

## When to use

- Teams deciding whether to use hosted Jev, fine-tune their own classifier or try an open-source decision model, who want sourced claims and a harness to test on their own data.
- Mismatch: current pricing or capability facts; the report's data snapshot is 2026-09-29 and some details (for example input types) may have changed since.

## How it works

`eval/jev_client.py` calls `https://api.typesafe.ai/v1/systemone` with typed `noul`, `choice` and `score` questions; `eval/run_eval.py` runs a sample file and `eval/metrics.py` computes triage-oriented metrics. The report itself states it ran no benchmarks: its figures come from the vendor, third parties or project authors. Integration evidence: [`eval/jev_client.py`](https://github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/eval/jev_client.py).

## Get started

Read the English report, or run the harness on the example samples.

```sh
git clone https://github.com/Chorylee7/JEV.git && cd JEV
# report: REPORT-EN.md (English) or README.md (Chinese)
python eval/run_eval.py --samples eval/samples.example.jsonl --provider mock   # offline
# --provider jev needs TYPESAFE_API_KEY (billable)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- English report: [github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/REPORT-EN.md](https://github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/REPORT-EN.md)
- Eval harness README: [github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/eval/README.md](https://github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/eval/README.md)
- Open-source projects data: [github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/data/open-source-projects.csv](https://github.com/Chorylee7/JEV/blob/1bb6f81671d43ee039d3ceeb12da075685dc49fc/data/open-source-projects.csv)

## Limits and data handling

Figures are a 2026-09-21/29 snapshot and, per the report, mostly self-reported by the vendor or project authors; it ran no tests of its own. Live harness runs send your samples to TypeSafe. Report text is CC BY 4.0 (the licence file covers the repository).

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 1bb6f81671d4](https://github.com/Chorylee7/JEV/tree/1bb6f81671d43ee039d3ceeb12da075685dc49fc). Inspected the README, LICENSE and `eval/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
