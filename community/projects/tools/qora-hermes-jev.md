# qora-Hermes-jev by ValueMoon (Jev decision-routing middleware for Hermes Agent: tiered model routing, a direct-answer layer, pre-send guardrails and a daily budget)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Hermes Agent plugin (plugin ID `jev-router`; the repo was renamed from jev-router on 2026-12-08) that runs before the first main-model call of each turn: Jev classifies the request as simple, medium or hard and assesses risk, and the middleware rewrites the model to a cheaper one when that is safe, keeping hard, risky or low-confidence turns on the flagship and failing open on timeout, error or a missing key. Version 1.4.0 adds pre-send guardrails and a daily budget gate, and an optional direct-answer intercept plus a portable `scripts/judge.py` CLI. The maintainer's own deployment logged 25 of 52 turns downgraded at a mean decision cost of about $0.00003.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ValueMoonLab/qora-Hermes-jev) |
| Maintainer | [ValueMoon](https://github.com/ValueMoonLab). Independently curated. |
| Format | Python plugin for Hermes Agent, plus a judge CLI |
| Requirements | A Hermes Agent build with the `llm_execution` middleware API and an OpenRouter API key. |
| License | [MIT](https://github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`__init__.py`](https://github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/__init__.py) at the pinned commit. |

## When to use

- Hermes Agent operators who want routine turns sent to cheaper models automatically, with a budget cap.
- Mismatch: other agent frameworks; it hooks Hermes' middleware API.

## How it works

`__init__.py` posts each turn's request to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with `~typesafe/jev-latest` by default (`scripts/judge.py` pins `typesafe/jev-1.14`), then maps tier and risk to the routes in `router.json`. Integration evidence: [`__init__.py`](https://github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/__init__.py).

## Get started

Copy the plugin into your Hermes plugins directory, add your OpenRouter key, map the routes to models on your gateway and enable it.

```sh
git clone https://github.com/ValueMoonLab/qora-Hermes-jev <HERMES_HOME>/plugins/jev-router
export OPENROUTER_API_KEY=sk-or-...
cp <HERMES_HOME>/plugins/jev-router/router.example.json <HERMES_HOME>/jev/router.json   # edit routes
hermes config set plugins.enabled '["<your-existing-plugins>","jev-router"]'
tail -1 <HERMES_HOME>/logs/jev-router.jsonl
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Agent skill notes: [github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/SKILL.md](https://github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/SKILL.md)
- Benchmark script: [github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/benchmark.py](https://github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/benchmark.py)
- Example routes: [github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/router.example.json](https://github.com/ValueMoonLab/qora-Hermes-jev/blob/f77dba7001afc2e7e1abb1194dfbe258380f05ac/router.example.json)

## Limits and data handling

The start of each turn's user request goes to OpenRouter and TypeSafe for the decision. Measured results are from the maintainer's own deployment (52 decisions). `plugins.enabled` is an allow-list, so enabling it wrongly can drop other plugins; the README warns about this.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit f77dba7001af](https://github.com/ValueMoonLab/qora-Hermes-jev/tree/f77dba7001afc2e7e1abb1194dfbe258380f05ac). Inspected the README, LICENSE and `__init__.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
