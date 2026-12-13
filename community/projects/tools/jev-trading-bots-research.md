# Jev Trading Bots Research by suenot (pinned catalog of 28 Jev trading projects with reproducible backtests)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A Russian-language research repository: `catalog.json` pins the URL and commit of 28 Jev trading projects found across 17 awesome lists (snapshot 2026-09-23), and `research/` holds the backtest adapters, rerun scripts and published aggregates for three of them. The report is careful about what a short or adapted backtest can show: in its own tables Jev's three-class daily forecasts scored below a simple online baseline, and the largest returns came from a trend core run without Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/suenot/jev-trading-bots-research) |
| Maintainer | [suenot](https://github.com/suenot). Independently curated. |
| Format | Research report + Python/TypeScript backtest scripts |
| Requirements | Python 3 and Node for the scripts; a Jev key and your own market-data warehouse to rerun the live-Jev parts (the author's data paths are private). |
| License | [MIT](https://github.com/suenot/jev-trading-bots-research/blob/45a2f30aba785d89ccd193b6333038844b843255/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`research/run_jev_stock_crypto.py`](https://github.com/suenot/jev-trading-bots-research/blob/45a2f30aba785d89ccd193b6333038844b843255/research/run_jev_stock_crypto.py) at the pinned commit. |

## When to use

- Anyone weighing Jev for trading decisions who wants pinned sources, rerunnable adapters and honest negative results rather than marketing numbers.
- Mismatch: a ready trading bot or investment advice; the backtests are short or adapted, and full reproduction needs market data that isn't published.

## How it works

`research/run_jev_stock_crypto.py` adapts `sosopop/jev_stock`'s technical features to closed BTC/ETH/SOL days and asks Jev (`jev-1.13.0`) for up/flat/down classes; `run_waxmell.py` replays recovered Bybit order-book windows through `Waxmell114514/jev-trade`. `clone_pinned.py` fetches the pinned upstream revisions and checks their SHAs. Integration evidence: [`research/run_jev_stock_crypto.py`](https://github.com/suenot/jev-trading-bots-research/blob/45a2f30aba785d89ccd193b6333038844b843255/research/run_jev_stock_crypto.py).

## Get started

Clone, fetch the pinned upstream projects, then read the report and published aggregates.

```sh
git clone https://github.com/suenot/jev-trading-bots-research.git && cd jev-trading-bots-research
python3 research/clone_pinned.py --only all
less research/REPORT.ru.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Report: [github.com/suenot/jev-trading-bots-research/blob/45a2f30aba785d89ccd193b6333038844b843255/research/REPORT.ru.md](https://github.com/suenot/jev-trading-bots-research/blob/45a2f30aba785d89ccd193b6333038844b843255/research/REPORT.ru.md)
- Pinned catalog: [github.com/suenot/jev-trading-bots-research/blob/45a2f30aba785d89ccd193b6333038844b843255/catalog.json](https://github.com/suenot/jev-trading-bots-research/blob/45a2f30aba785d89ccd193b6333038844b843255/catalog.json)
- Published results: [github.com/suenot/jev-trading-bots-research/tree/45a2f30aba785d89ccd193b6333038844b843255/research/published_results](https://github.com/suenot/jev-trading-bots-research/tree/45a2f30aba785d89ccd193b6333038844b843255/research/published_results)

## Limits and data handling

Research only, not financial advice; past backtest results don't predict returns. Heavy runs used the author's private server and data warehouse; only aggregates and selected decision records are published. The catalog is a 2026-09-23 snapshot. Report in Russian.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 45a2f30aba78](https://github.com/suenot/jev-trading-bots-research/tree/45a2f30aba785d89ccd193b6333038844b843255). Inspected the README, LICENSE and `research/run_jev_stock_crypto.py` at the pinned commit; nothing was installed or run on the review host. The catalog page restates no return figures as claims. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
