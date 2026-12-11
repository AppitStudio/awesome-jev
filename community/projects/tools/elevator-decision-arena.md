# Elevator Decision Arena by CircleCI Research (simulation benchmark racing Jev, Laya and classic dispatch algorithms on which elevator car answers a call)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A reproducible, browser-based benchmark of one everyday decision: which elevator car answers a hall call. Two contestants race side by side on the same building, passengers, seed and events; contestants can be classic algorithms or live decision models (Jev via the TypeSafe API, Laya locally), with a setup check for controlled comparisons, a leaderboard and an audit view of every model request. The README reports that Jev given a per-car arrival estimate came within about a second of the Nearest-Car heuristic, and Jev on raw numbers did clearly worse.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/CircleCI-Research/elevator-decision-arena) |
| Maintainer | [CircleCI Research](https://github.com/CircleCI-Research). Independently curated. |
| Format | Static web app + Node.js runner (TypeScript, no dependencies) |
| Requirements | A browser for algorithms only; for live models, Node 22.6+ and a `TYPESAFE_API_KEY` (Python 3.12 + uv for optional local Laya). |
| License | [Apache-2.0](https://github.com/CircleCI-Research/elevator-decision-arena/blob/46ad101da74d67b703f3ad41db035c1791299b85/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`runner/src/backends.ts`](https://github.com/CircleCI-Research/elevator-decision-arena/blob/46ad101da74d67b703f3ad41db035c1791299b85/runner/src/backends.ts) at the pinned commit. |

## When to use

- Comparing Jev against classic heuristics on a concrete control decision, and seeing how much the state encoding matters.
- Mismatch: claims about real buildings (the building, traffic and physics are simulated) or production dispatch.

## How it works

`runner/src/backends.ts` calls `https://api.typesafe.ai/v1/systemone` with the pinned model `jev-1.13.0` and checks every response's model against it; `runner/src/encoding.ts` defines the state encodings (raw numbers vs. per-car arrival estimates). Integration evidence: [`runner/src/backends.ts`](https://github.com/CircleCI-Research/elevator-decision-arena/blob/46ad101da74d67b703f3ad41db035c1791299b85/runner/src/backends.ts).

## Get started

Open the app for algorithms only, or start the runner with a TypeSafe key in a private env file and open it from the runner's address.

```sh
git clone https://github.com/CircleCI-Research/elevator-decision-arena.git && cd elevator-decision-arena
mkdir -p ~/.config/elevator-arena && (umask 077; echo 'TYPESAFE_API_KEY=...' > ~/.config/elevator-arena/env)
cd runner && npm start   # then open http://127.0.0.1:8787/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (quick start, results so far): [github.com/CircleCI-Research/elevator-decision-arena/blob/46ad101da74d67b703f3ad41db035c1791299b85/README.md](https://github.com/CircleCI-Research/elevator-decision-arena/blob/46ad101da74d67b703f3ad41db035c1791299b85/README.md)
- Model setups: [github.com/CircleCI-Research/elevator-decision-arena/blob/46ad101da74d67b703f3ad41db035c1791299b85/docs/model-setups.md](https://github.com/CircleCI-Research/elevator-decision-arena/blob/46ad101da74d67b703f3ad41db035c1791299b85/docs/model-setups.md)
- Runner: [github.com/CircleCI-Research/elevator-decision-arena/tree/46ad101da74d67b703f3ad41db035c1791299b85/runner](https://github.com/CircleCI-Research/elevator-decision-arena/tree/46ad101da74d67b703f3ad41db035c1791299b85/runner)

## Limits and data handling

Results are rankings inside the simulation (eda-sim 0.2), reported by the maintainers; not re-run on the review host. Live runs spend TypeSafe credit per decision; the README asks agents to estimate cost before paid calls. Jev results are for `jev-1.13.0`.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 46ad101da74d](https://github.com/CircleCI-Research/elevator-decision-arena/tree/46ad101da74d67b703f3ad41db035c1791299b85). Inspected the README, LICENSE and `runner/src/backends.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
