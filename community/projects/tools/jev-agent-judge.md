# jev-agent-judge by crzyc0d3r (post-run evaluation of agent traces with Jev, logged as Opik experiments)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Evaluates a refund-support agent's recorded runs with one Jev request per trace: four rubric questions (grounding, helpfulness and more) plus an injection guard, with deterministic hard checks first. Middle scores go to human review instead of being rounded to pass or fail, and results can be recorded as Opik experiments. The README explains what each number does and doesn't mean.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/crzyc0d3r/jev-agent-judge) |
| Maintainer | [crzyc0d3r](https://github.com/crzyc0d3r). Independently curated. |
| Format | Python package (CLI runner + optional Opik metric) |
| Requirements | Python 3, a TypeSafe key for live mode, and optionally Opik. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_eval/client.py`](https://github.com/crzyc0d3r/jev-agent-judge/blob/e40844e45477bbda812465e02fbf80e497181449/jev_eval/client.py) at the pinned commit. |

## When to use

- You want a cheap, typed judge for recorded agent runs with a human-review band.
- Mismatch: if you need a pre-execution guard; the README says this is post-run evaluation only.

## How it works

`jev_eval/client.py` is a standard-library HTTP client that sends one request per trace to TypeSafe with bounded retries; `rubric.py` allowlists the evidence the judge may see and `scoring.py` routes results to pass, review or fail. Integration evidence: [`jev_eval/client.py`](https://github.com/crzyc0d3r/jev-agent-judge/blob/e40844e45477bbda812465e02fbf80e497181449/jev_eval/client.py).

## Get started

Install in a virtual environment, run the offline demo, then live mode with your key.

```sh
git clone https://github.com/crzyc0d3r/jev-agent-judge
cd jev-agent-judge
python -m venv .venv && source .venv/bin/activate
python -m pip install -e '.[dev]'
python -m jev_eval.runner              # offline
python -m jev_eval.runner --mode live  # calls Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture diagram: [github.com/crzyc0d3r/jev-agent-judge/blob/e40844e45477bbda812465e02fbf80e497181449/docs/architecture.svg](https://github.com/crzyc0d3r/jev-agent-judge/blob/e40844e45477bbda812465e02fbf80e497181449/docs/architecture.svg)

## Limits and data handling

Trace evidence goes to TypeSafe in live mode. The bundled dataset is a single refund-support example. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit e40844e45477](https://github.com/crzyc0d3r/jev-agent-judge/tree/e40844e45477bbda812465e02fbf80e497181449). Inspected the README, repository root (no LICENSE file) and `jev_eval/client.py` at the pinned commit; not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
