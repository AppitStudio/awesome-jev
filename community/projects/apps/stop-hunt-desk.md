# Stop-Hunt Desk by CryptoCT01 (a paper-trading crypto dashboard on CoinMarketCap data where Jev picks whether and how to trade each stop-hunt zone)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A self-hosted dashboard built for the Build with CMC hackathon. It turns CoinMarketCap derivatives data (open interest, funding, liquidations) and OHLCV into ranked stop-hunt zones on the top crypto perpetuals. After each 4h close Jev decides for each top zone whether to take it, where in the zone to place the limit, how far beyond it to put the stop and which level to target, choosing only among options computed from the data; rule guardrails then check the plan. Two $1,000 paper books (Jev plans and a sweep-and-reclaim rule) are scored on live CMC prices. Paper only: there is no exchange order code.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/CryptoCT01/stop-hunt-desk) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/CryptoCT01/stop-hunt-desk#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build. You need your own CoinMarketCap API key and an OpenRouter key for Jev plans (optional); usage is billed to your accounts. Checked 2026-12-07. |
| Jev evidence | [`src/jev.ts`](https://github.com/CryptoCT01/stop-hunt-desk/blob/d92e7a852e5402fc922f938ac88d5ebbd2d8ad03/src/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [CryptoCT01](https://github.com/CryptoCT01). Independently curated. |
| Format | TypeScript web app (Bun) |
| Platform and availability | Self-hosted web dashboard (Bun server, browser UI). |
| Jev's role | Answers four typed questions per zone (take or skip, entry, stop buffer in ATR, target level) from options computed in code; guardrails and the paper engine do the rest. |
| Requirements | Bun 1.1+, a CoinMarketCap API key, and optionally an OpenRouter key (Jev is called as `typesafe/jev-1.13`). |
| License | [MIT](https://github.com/CryptoCT01/stop-hunt-desk/blob/d92e7a852e5402fc922f938ac88d5ebbd2d8ad03/LICENSE) |

## When to use

- Crypto developers curious how a decision model can choose among precomputed trade options with hard guardrails around it.
- Mismatch: live trading; it only paper-trades and is not financial advice.

## How it works

`src/jev.ts` builds the zone state from CMC data and posts `choice` and `score` questions to `https://openrouter.ai/api/alpha/decisions` with model `typesafe/jev-1.13`; prices Jev can pick are only the NEAR/MID/FAR and level options computed in code. Integration evidence: [`src/jev.ts`](https://github.com/CryptoCT01/stop-hunt-desk/blob/d92e7a852e5402fc922f938ac88d5ebbd2d8ad03/src/jev.ts).

## Get started

Copy the env file, add your keys, run the tests and start the server.

```sh
git clone https://github.com/CryptoCT01/stop-hunt-desk.git && cd stop-hunt-desk
cp .env.example .env   # CMC_API_KEY=...  OPENROUTER_API_KEY=... (optional)
bun test ./test/
bun src/server.ts      # http://127.0.0.1:3860
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video on X: [x.com/CryptoCT01/status/2129838786687168575](https://x.com/CryptoCT01/status/2129838786687168575)
- Sweep rule: [github.com/CryptoCT01/stop-hunt-desk/blob/d92e7a852e5402fc922f938ac88d5ebbd2d8ad03/src/sweep.ts](https://github.com/CryptoCT01/stop-hunt-desk/blob/d92e7a852e5402fc922f938ac88d5ebbd2d8ad03/src/sweep.ts)

## Limits and data handling

Market data and zone context go to OpenRouter and TypeSafe. Paper results and backtests are the maintainer's own and do not predict real returns. Not financial advice.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit d92e7a852e54](https://github.com/CryptoCT01/stop-hunt-desk/tree/d92e7a852e5402fc922f938ac88d5ebbd2d8ad03). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
