# jevjudge by Suraj Mhaske (layered evaluation for AI agent runs: free tool-contract and code checks first, then a Jev judge, escalating only unsure verdicts)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Python library and CLI for evaluating agent runs from logs, OpenTelemetry traces or LangChain/OpenAI/Claude transcripts. Free deterministic tool-contract checks (unknown tools, schema violations, duplicate side effects) and code graders on final state run first; then Jev judges all metrics in one batched request, accepting when the top label probability passes a threshold and sending the rest to a Claude fallback or a human queue. Adds pass@k over repeated trials, failure analysis with the first wrong step, and a regression gate that only flags statistically real drops. Cost and latency figures are the author's.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/surajmhaske02/jev-as-judge) |
| Maintainer | [Suraj Mhaske](https://github.com/surajmhaske02). Independently curated. |
| Format | Python library and CLI |
| Requirements | Python 3; a TypeSafe API key; optional Anthropic key for the fallback. |
| License | [MIT](https://github.com/surajmhaske02/jev-as-judge/blob/c749aa2cea230dff9d08bd85404d7ad75c7ca9b1/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jevjudge/client.py`](https://github.com/surajmhaske02/jev-as-judge/blob/c749aa2cea230dff9d08bd85404d7ad75c7ca9b1/src/jevjudge/client.py) at the pinned commit. |

## When to use

- Teams running agent evals in CI who want cheap judging and statistically sound regression checks.
- Mismatch: judging long-form writing quality where reasoning is needed.

## How it works

`src/jevjudge/client.py` is a TypeSafe client (`https://api.typesafe.ai`) with retries, output-contract validation, a disk cache and cost tracking. Integration evidence: [`src/jevjudge/client.py`](https://github.com/surajmhaske02/jev-as-judge/blob/c749aa2cea230dff9d08bd85404d7ad75c7ca9b1/src/jevjudge/client.py).

## Get started

Install from GitHub and set your key, then run the quickstart example.

```sh
pip install "git+https://github.com/surajmhaske02/jev-as-judge.git"
export TYPESAFE_API_KEY=...
python examples/quickstart.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- GitHub Actions example: [github.com/surajmhaske02/jev-as-judge/blob/main/docs/github-actions-example.yml](https://github.com/surajmhaske02/jev-as-judge/blob/main/docs/github-actions-example.yml)

## Limits and data handling

Agent transcripts and outputs are sent to TypeSafe (and Anthropic for fallback).

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit c749aa2cea23](https://github.com/surajmhaske02/jev-as-judge/tree/c749aa2cea230dff9d08bd85404d7ad75c7ca9b1). Inspected the README, LICENSE and `src/jevjudge/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
