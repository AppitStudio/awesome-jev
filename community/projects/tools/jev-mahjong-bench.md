# jev-mahjong-bench by hamakyo (a reproducible riichi mahjong benchmark comparing Jev, GPT, Mortal and confidence-gated hybrids)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A benchmark harness that gives Jev, GPT (with structured outputs), Gemini and OpenAI Decisions, the Mortal mahjong AI, a random player and confidence-gated hybrids the same riichi mahjong states and legal discards. It measures legal-action rate, agreement with a reference move, latency, calibration (ECE, Brier) and token use, and can run full games through RiichiEnv with a live dashboard, replay viewer and video export. MJAI replays can be imported as datasets. README in Japanese and English.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hamakyo/jev-mahjong-bench) |
| Maintainer | [hamakyo](https://github.com/hamakyo). Independently curated. |
| Format | TypeScript (Node.js 20+, pnpm) + Python (uv, RiichiEnv 0.4.10) |
| Requirements | Node.js 20+ and pnpm 10+; uv and Python 3.11+ for replay import and full games; a TypeSafe API key for the Jev agent (OpenAI, Gemini keys optional). |
| License | [MIT](https://github.com/hamakyo/jev-mahjong-bench/blob/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/agents/jev.ts`](https://github.com/hamakyo/jev-mahjong-bench/blob/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22/src/agents/jev.ts) at the pinned commit. |

## When to use

- Researchers comparing decision models and LLMs on a closed-set game decision with calibration, not just accuracy.
- Mismatch: a strong mahjong AI; the bundled dataset is a toy fixture and the reference move is not ground truth.

## How it works

`src/agents/jev.ts` uses the `@typesafe-ai/sdk` client to send the game state with a `choice` question over the legal discards to `systemOne`, and records the chosen tile, probabilities and latency; the hybrid mode falls back to another agent when Jev's confidence is low. Integration evidence: [`src/agents/jev.ts`](https://github.com/hamakyo/jev-mahjong-bench/blob/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22/src/agents/jev.ts).

## Get started

Install with pnpm; the bundled sample benchmark runs offline.

```sh
git clone https://github.com/hamakyo/jev-mahjong-bench.git && cd jev-mahjong-bench
pnpm install
pnpm check
pnpm bench:sample   # offline toy fixture
# live: set TYPESAFE_API_KEY and run pnpm bench -- ...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- English README: [github.com/hamakyo/jev-mahjong-bench/blob/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22/README.md](https://github.com/hamakyo/jev-mahjong-bench/blob/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22/README.md)
- Japanese README: [github.com/hamakyo/jev-mahjong-bench/blob/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22/README.ja.md](https://github.com/hamakyo/jev-mahjong-bench/blob/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22/README.ja.md)

## Limits and data handling

Game states go to TypeSafe and any other provider you enable. The README notes the reference action is a comparison target, not mathematical ground truth.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 7a4aaccaf9ac](https://github.com/hamakyo/jev-mahjong-bench/tree/7a4aaccaf9acca5d7cd767f69c2f140ecc044c22). Inspected the README, LICENSE and `src/agents/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
