# jev-eval by PianoFanatic13 (grades agent traces in CI with small Jev yes/no questions and thresholds fitted to your labels)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Python CLI and GitHub Action that reads agent traces (OpenAI, Anthropic, LangGraph, OpenTelemetry, OpenAI Agents SDK or its own JSON), asks Jev a set of small yes/no questions per trace and turns the answers into per-metric pass/fail verdicts written as JUnit XML (plus an HTML report), so CI fails when quality drops. Pass/fail cut-offs can be fitted to your own labelled data, and verdicts Jev is unsure about can cascade to an LLM judge. Custom metrics are YAML files; a DeepEval adapter is included. The maintainer's study reports 95.2% accuracy on 230 BFCL items and 73.8% on 80 τ-bench runs for Jev 1.14, with small-sample caveats. Distinct from the listed Clementtang jev-eval audit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/PianoFanatic13/jev-eval) |
| Maintainer | [PianoFanatic13](https://github.com/PianoFanatic13). Independently curated. |
| Format | Python CLI + GitHub Action |
| Requirements | Python, an OpenRouter key with access to Jev (`OPENROUTER_JEV_KEY`), and optionally a judge key (`OPENROUTER_JUDGE_KEY`). Not on PyPI yet; install from Git. |
| License | [MIT](https://github.com/PianoFanatic13/jev-eval/blob/33c300896e1a8f088751df591b05449739d6d487/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_eval/jev.py`](https://github.com/PianoFanatic13/jev-eval/blob/33c300896e1a8f088751df591b05449739d6d487/src/jev_eval/jev.py) at the pinned commit. |

## When to use

- Teams who want every agent trace graded in CI at low cost, with thresholds calibrated on their own labels.
- Mismatch: a general eval platform or dashboard; it does trace grading only.

## How it works

`src/jev_eval/jev.py` posts state and questions to OpenRouter's alpha Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with model `typesafe/jev-1.14`; `src/jev_eval/config.py` loads `jev.yaml` metrics, thresholds and the optional judge cascade. Integration evidence: [`src/jev_eval/jev.py`](https://github.com/PianoFanatic13/jev-eval/blob/33c300896e1a8f088751df591b05449739d6d487/src/jev_eval/jev.py).

## Get started

Install from Git, initialise a config, import traces and run it with JUnit output.

```sh
pip install git+https://github.com/PianoFanatic13/jev-eval
export OPENROUTER_JEV_KEY=...
jev-eval init
jev-eval import runs/
jev-eval run runs/ --junit results.xml --html report.html
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Examples: [github.com/PianoFanatic13/jev-eval/tree/33c300896e1a8f088751df591b05449739d6d487/examples](https://github.com/PianoFanatic13/jev-eval/tree/33c300896e1a8f088751df591b05449739d6d487/examples)
- GitHub Action: [github.com/PianoFanatic13/jev-eval/blob/33c300896e1a8f088751df591b05449739d6d487/action.yml](https://github.com/PianoFanatic13/jev-eval/blob/33c300896e1a8f088751df591b05449739d6d487/action.yml)

## Limits and data handling

Trace content goes to OpenRouter/Jev (and to an LLM judge if configured). The README notes the OpenRouter Decisions endpoint is alpha and that Jev is weakest where values must be worked out from the request. Benchmarks are the maintainer's own, on small samples.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 33c300896e1a](https://github.com/PianoFanatic13/jev-eval/tree/33c300896e1a8f088751df591b05449739d6d487). Inspected the README, LICENSE and `src/jev_eval/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
