# jev-router by ValueMoonLab (Hermes Agent middleware where Jev rates each turn simple, medium or hard and risky or not, so easy turns go to a cheaper model)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Hermes Agent plugin that runs before the first main-model call of each turn. Jev, reached through OpenRouter, sorts the request into simple, medium or hard and judges whether it is risky (irreversible operations, production config, real money). Simple or medium low-risk turns are switched to a cheaper model on the same provider; hard, risky or low-confidence turns stay on your flagship. It fails open on timeouts, errors or a missing key, makes one decision per turn and logs every routing choice. The maintainer's own deployment log shows 25 of 52 turns moved to cheaper models at about $0.00003 per decision.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ValueMoonLab/jev-router) |
| Maintainer | [ValueMoonLab](https://github.com/ValueMoonLab). Independently curated. |
| Format | Python Hermes Agent plugin (middleware) |
| Requirements | A Hermes Agent build with the plugin middleware API, and an OpenRouter API key (Jev is called as `~typesafe/jev-latest` through OpenRouter's decisions endpoint). |
| License | [MIT](https://github.com/ValueMoonLab/jev-router/blob/212e00a3b2eb61bfb59441764763ecbe7e2147a7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`__init__.py`](https://github.com/ValueMoonLab/jev-router/blob/212e00a3b2eb61bfb59441764763ecbe7e2147a7/__init__.py) at the pinned commit. |

## When to use

- Hermes users paying flagship prices for many trivial turns who want easy ones moved to cheaper models.
- Mismatch: setups with one model only, or where every turn must stay on the same model for consistency.

## How it works

`__init__.py` posts the turn to `https://openrouter.ai/api/alpha/decisions` with model `~typesafe/jev-latest`, a `choice` question for the tier and a `noul` question for risk; risk at 0.5 or above, or low tier confidence, keeps the flagship, otherwise `request["model"]` is rewritten to the route in `router.json`. Integration evidence: [`__init__.py`](https://github.com/ValueMoonLab/jev-router/blob/212e00a3b2eb61bfb59441764763ecbe7e2147a7/__init__.py).

## Get started

Copy the plugin into your Hermes plugins folder, add your OpenRouter key, map the three routes to models on your gateway and enable the plugin.

```sh
git clone https://github.com/ValueMoonLab/jev-router.git
cp -r jev-router <HERMES_HOME>/plugins/jev-router
export OPENROUTER_API_KEY=sk-or-...
cp jev-router/router.example.json <HERMES_HOME>/jev/router.json   # map simple/medium/hard to your models
hermes config set plugins.enabled '["<existing plugins>","jev-router"]'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark script: [github.com/ValueMoonLab/jev-router/blob/212e00a3b2eb61bfb59441764763ecbe7e2147a7/benchmark.py](https://github.com/ValueMoonLab/jev-router/blob/212e00a3b2eb61bfb59441764763ecbe7e2147a7/benchmark.py)
- Example routes: [github.com/ValueMoonLab/jev-router/blob/212e00a3b2eb61bfb59441764763ecbe7e2147a7/router.example.json](https://github.com/ValueMoonLab/jev-router/blob/212e00a3b2eb61bfb59441764763ecbe7e2147a7/router.example.json)

## Limits and data handling

Each turn's request text goes to OpenRouter and TypeSafe. The savings figures come from the maintainer's own 52-decision log. Hermes' local usage accounting shows the configured model, not the routed one, so check provider logs.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 212e00a3b2eb](https://github.com/ValueMoonLab/jev-router/tree/212e00a3b2eb61bfb59441764763ecbe7e2147a7). Inspected the README, LICENSE and `__init__.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
