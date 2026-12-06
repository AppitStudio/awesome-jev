# Country Simulator (国家模拟器) by iyohesohoka646-dotcom (a governing sim where Jev can pick each agency's next action from rule-checked candidates)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A browser governing game (Chinese UI) set in a fictional country with three regions and 29 actors: you pause time, draft decrees and watch agencies decide and carry them out, then check regional changes, budgets and ledgers. A Lua world kernel generates legal candidate actions for each actor; by default a labelled local rule policy picks among them, and with `DECISION_MODE=jev` Jev (via OpenRouter) chooses one candidate per actor, while the host still validates and commits it. Failures are reported, never silently swapped for local rules.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game) |
| Maintainer | [iyohesohoka646-dotcom](https://github.com/iyohesohoka646-dotcom). Independently curated. |
| Format | Node.js web app + Python decision worker + Lua kernel (Docker compose available) |
| Requirements | Node.js 18+; Python for the decision worker; an OpenRouter API key only for the optional Jev mode. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev/openrouter.py`](https://github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game/blob/bf42df0bab88224d364fbfc4338e090d4091a7d6/jev/openrouter.py) at the pinned commit. |

## When to use

- Players and simulation builders curious how a decision model behaves as many agents choosing from rule-checked options.
- Mismatch: English-language play; the UI and docs are in Chinese.

## How it works

`jev/openrouter.py` sends each actor's candidate packet to OpenRouter's decisions endpoint with model `typesafe/jev-1.14-20261014` and a choice question over the candidate ids, validates the answer against the request, and returns one candidate; `B_JEV_INTEGRATION.md` documents the opt-in mode. Integration evidence: [`jev/openrouter.py`](https://github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game/blob/bf42df0bab88224d364fbfc4338e090d4091a7d6/jev/openrouter.py).

## Get started

Install and start the local server, then open the studio page; Jev mode is opt-in.

```sh
git clone https://github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game.git && cd jev-hybrid-decision-game
npm ci
npm start   # http://127.0.0.1:4173/studio/
# Jev mode: export OPENROUTER_API_KEY=... DECISION_MODE=jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration notes (Chinese): [github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game/blob/bf42df0bab88224d364fbfc4338e090d4091a7d6/B_JEV_INTEGRATION.md](https://github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game/blob/bf42df0bab88224d364fbfc4338e090d4091a7d6/B_JEV_INTEGRATION.md)
- Verification notes: [github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game/blob/bf42df0bab88224d364fbfc4338e090d4091a7d6/VERIFICATION.md](https://github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game/blob/bf42df0bab88224d364fbfc4338e090d4091a7d6/VERIFICATION.md)

## Limits and data handling

In Jev mode, candidate packets go to OpenRouter and TypeSafe with your key and may incur charges. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit bf42df0bab88](https://github.com/iyohesohoka646-dotcom/jev-hybrid-decision-game/tree/bf42df0bab88224d364fbfc4338e090d4091a7d6). Inspected the README, LICENSE and `jev/openrouter.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
