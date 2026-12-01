# jev-trader by Jien Weng Lai (paper-trading research system for mean reversion and CEX-DEX arbitrage; Jev proposes a typed strategy decision and a deterministic risk gate can veto it)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Paper-trading research code: normalized Binance and Hyperliquid order books feed an arbitrage evaluator, Jev proposes a typed strategy decision (Choice, Score, Noul and confidence), the measured net edge after fees and gas replaces Jev's edge estimate, and a deterministic risk gate vetoes stale, thin, low-confidence or over-leveraged trades. Live credentials and order submission are not implemented, and without a key the default policy always returns NO_TRADE. The README reports no trading results yet and lists a known gap in how NO_TRADE decisions are booked in replay. Not financial advice.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JienWeng/jev-trader) |
| Maintainer | Jien Weng Lai ([JienWeng](https://github.com/JienWeng)). Independently curated. |
| Format | Python package and CLI (uv) |
| Requirements | Python with uv; a TypeSafe API key for the Jev policy. |
| License | [MIT](https://github.com/JienWeng/jev-trader/blob/908905fff60b7553f170897362e36de179f8b727/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_trader/typesafe_policy.py`](https://github.com/JienWeng/jev-trader/blob/908905fff60b7553f170897362e36de179f8b727/src/jev_trader/typesafe_policy.py) at the pinned commit. |

## When to use

- Researchers studying a decision model as a policy layer under a hard deterministic risk gate.
- Mismatch: live trading; no orders are placed and no results are published.

## How it works

`src/jev_trader/typesafe_policy.py` posts the market state and typed questions to `https://api.typesafe.ai/v1/systemone` and validates the answers into a decision that never places an order. Integration evidence: [`src/jev_trader/typesafe_policy.py`](https://github.com/JienWeng/jev-trader/blob/908905fff60b7553f170897362e36de179f8b727/src/jev_trader/typesafe_policy.py).

## Get started

Install with uv and run the tests or a replay with the safe or TypeSafe policy.

```sh
git clone https://github.com/JienWeng/jev-trader && cd jev-trader
uv sync && uv run pytest
uv run jev-trader --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Risk gate and pipeline: [github.com/JienWeng/jev-trader/tree/main/src/jev_trader](https://github.com/JienWeng/jev-trader/tree/main/src/jev_trader)

## Limits and data handling

Market state goes to TypeSafe when the Jev policy is on. No backtest or paper results are committed. Not financial advice.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 908905fff60b](https://github.com/JienWeng/jev-trader/tree/908905fff60b7553f170897362e36de179f8b727). Inspected the README, LICENSE and `src/jev_trader/typesafe_policy.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
