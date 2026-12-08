# jev-subagent-router by Birkan Kalyon (Jev grades each subagent task's difficulty so it goes to the cheapest smart-enough model across agy, codex and claude)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A set of Python scripts that pick a model for each AI subagent task. Jev rates the task's difficulty from low to max, which sets a minimum Artificial Analysis intelligence score; the router then lists routes in order of cost, free `agy` and `codex` quotas first and paid `claude` last, with ready-to-run commands, and you fall through when a quota is used up. A weekly job rebuilds the model catalog from the CLIs' own model lists and refuses to write a broken one, and a status line shows 5-hour and weekly quota. If Jev is unreachable the difficulty falls back to medium. Distinct from the listed jev-subagent-router (Bender-88's jev-router). Some file names and output are in Turkish.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bbbirkan/jev-subagent-router) |
| Maintainer | [Birkan Kalyon](https://github.com/bbbirkan). Independently curated. |
| Format | Python scripts + shell jobs |
| Requirements | Python 3, an OpenRouter key (`OPENROUTER_API_KEY`) for the Jev difficulty calls and model prices, and the `agy`, `codex` and/or `claude` CLIs you route to. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`zorluk.py`](https://github.com/bbbirkan/jev-subagent-router/blob/d47ce579b178ef08b4184d09c985d386b94173f5/zorluk.py) at the pinned commit. |

## When to use

- People running several coding-agent CLIs with free or quota plans who want routine tasks kept off their most expensive model.
- Mismatch: single-provider setups; the value comes from spreading work across agy, codex and claude.

## How it works

`zorluk.py` posts the task text to OpenRouter's alpha Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with model `~typesafe/jev-latest`, raises a level only on confidence, and floors risky topics at high; `secici.py` combines that with `katalog.json` to rank the routes. Integration evidence: [`zorluk.py`](https://github.com/bbbirkan/jev-subagent-router/blob/d47ce579b178ef08b4184d09c985d386b94173f5/zorluk.py).

## Get started

Set your OpenRouter key, build the catalog, then ask the selector for a route.

```sh
git clone https://github.com/bbbirkan/jev-subagent-router && cd jev-subagent-router
export OPENROUTER_API_KEY=...
python3 katalog.py guncelle
python3 secici.py "find the root cause of the look-ahead bug in the engine"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Selector: [github.com/bbbirkan/jev-subagent-router/blob/d47ce579b178ef08b4184d09c985d386b94173f5/secici.py](https://github.com/bbbirkan/jev-subagent-router/blob/d47ce579b178ef08b4184d09c985d386b94173f5/secici.py)
- Catalog builder: [github.com/bbbirkan/jev-subagent-router/blob/d47ce579b178ef08b4184d09c985d386b94173f5/katalog.py](https://github.com/bbbirkan/jev-subagent-router/blob/d47ce579b178ef08b4184d09c985d386b94173f5/katalog.py)

## Limits and data handling

Task text is sent to OpenRouter for Jev scoring. Intelligence scores come from Artificial Analysis and prices from OpenRouter and are used as relative cost only. The repository has no licence file.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit d47ce579b178](https://github.com/bbbirkan/jev-subagent-router/tree/d47ce579b178ef08b4184d09c985d386b94173f5). Inspected the README, the repository root (no licence file) and `zorluk.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
