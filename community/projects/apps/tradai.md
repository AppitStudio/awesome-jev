# Tradai by Nuno Gomes (local advisory-only dashboard for a solo investor; Claude and Jev make daily recommendations)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted dashboard for monitoring a portfolio and a watch list of EU- and US-listed stocks and ETFs. Once a day after the US close, a worker pulls prices, news and technicals and runs the analysis with the Claude Agent CLI and Jev: typed decisions per holding over 6, 12 and 24 months, and per tracked name over 1, 3 and 6 months, from several lenses such as fundamentals, technicals and news. It writes recommendations and alerts locally and never places trades.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gonun13/tradai) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/gonun13/tradai#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (MIT); Jev calls use your own TypeSafe key and Claude runs on your subscription. Checked 2026-12-04. |
| Jev evidence | [`worker/infrastructure/adapters/jev.py`](https://github.com/gonun13/tradai/blob/a51489d215fcd975ca6339cfd3517f22f17e6fb3/worker/infrastructure/adapters/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Nuno Gomes (gonun13)](https://github.com/gonun13). Independently curated. |
| Format | Docker Compose app (PHP API, Python worker, web UI) |
| Platform and availability | Self-hosted web app (Docker Compose) on 127.0.0.1:3000. |
| Jev's role | Answers the typed Choice and Noul decisions per holding and horizon that the recommendations are built from. |
| Requirements | Docker with Compose; a TypeSafe API key and a signed-in Claude subscription for advisory; optional market-data and news API keys. |
| License | [MIT](https://github.com/gonun13/tradai/blob/a51489d215fcd975ca6339cfd3517f22f17e6fb3/LICENSE) |

## When to use

- Individual investors who want structured daily second opinions on their own holdings, kept on their own machine.
- Mismatch: automated trading or financial advice; it is advisory only.

## How it works

`worker/infrastructure/adapters/jev.py` posts state and questions to `https://api.typesafe.ai/v1/systemone` (model from `TYPESAFE_MODEL`, default `jev-latest`), sharing guidance once per call. Integration evidence: [`worker/infrastructure/adapters/jev.py`](https://github.com/gonun13/tradai/blob/a51489d215fcd975ca6339cfd3517f22f17e6fb3/worker/infrastructure/adapters/jev.py).

## Get started

Copy the env file and bring the stack up; the portfolio works without keys, advisory needs Claude and Jev.

```sh
git clone https://github.com/gonun13/tradai && cd tradai
cp .env.example .env   # TYPESAFE_API_KEY, optional data/news keys
bin/up -d              # http://127.0.0.1:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Product spec: [github.com/gonun13/tradai/blob/main/spec/PROJECT.md](https://github.com/gonun13/tradai/blob/main/spec/PROJECT.md)

## Limits and data handling

The full portfolio context goes to Anthropic (Claude) and TypeSafe. Not financial advice; recommendations can be wrong.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit a51489d215fc](https://github.com/gonun13/tradai/tree/a51489d215fcd975ca6339cfd3517f22f17e6fb3). Inspected the README, LICENSE and `worker/infrastructure/adapters/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
