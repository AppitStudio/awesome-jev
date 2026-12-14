# Game Playtest Harness by leo-lcy (Jev plays a game while DeepSeek and Kimi review whether the recorded play looks fun)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A command-line harness that records Jev playing a game through an adapter, extracts evidence (frames, event logs, repeated traces), then asks DeepSeek and Kimi to review the same runs independently against a six-question appeal rubric. Reports cite logged actions and the harness checks those citations. Ships four games (Dig Descent, Strategy Skirmish, Border Check and optional Mario World 1-1) and a published batch of recordings and reviews.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/leo-lcy/game-playtest) |
| Maintainer | [leo-lcy](https://github.com/leo-lcy). Independently curated. |
| Format | Python CLI with Godot web game adapters |
| Requirements | Python 3.11–3.13, Node.js 20+, Google Chrome; `TYPESAFE_API_KEY` for live play, plus `DEEPSEEK_API_KEY` and/or `MOONSHOT_API_KEY` for reviews. |
| License | [No project-wide licence stated (the bundled Apache-2.0 text, GAMECRAFT-LICENSE.txt, covers the GameCraft-Bench game builds)](https://github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/GAMECRAFT-LICENSE.txt) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`adapters/dig/serve.py`](https://github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/adapters/dig/serve.py) at the pinned commit. |

## When to use

- Game designers who want cheap automated play sessions plus a structured second opinion on which mechanics read as satisfying or frustrating.
- Mismatch: measuring real player enjoyment; the README is explicit that it predicts appeal and only human players can report it.

## How it works

Each adapter's `serve.py` sends the current observation, recent context and the legal actions to TypeSafe's System One API (`jev-latest`) and applies Jev's choice to the game; reviewers never control play. Adapter checks run one local decision with no keys. Integration evidence: [`adapters/dig/serve.py`](https://github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/adapters/dig/serve.py).

## Get started

Run the offline checks, then a two-run pilot and both reviews.

```sh
python3 -m venv .venv && . .venv/bin/activate
python -m pip install -r requirements.txt && npm ci
python playtest.py check dig
python playtest.py record dig runs/pilot --runs 2 --steps 30
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Sample review: [github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/docs/example-review.md](https://github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/docs/example-review.md)
- Recorded batch: [github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/runs/Jev_play_1_20261213_223924/README.md](https://github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/runs/Jev_play_1_20261213_223924/README.md)
- Review rubric: [github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/docs/rubric.md](https://github.com/leo-lcy/game-playtest/blob/9f13a4662261a919b26eb44943a8002f14f51ba5/docs/rubric.md)

## Limits and data handling

Game observations go to TypeSafe; selected frames go to DeepSeek and full videos to Moonshot (Kimi). The repo has no project-wide licence file: the only licence text is Apache-2.0 named for the bundled GameCraft-Bench builds, so check terms before reuse. Created 2026-12-14.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 9f13a4662261](https://github.com/leo-lcy/game-playtest/tree/9f13a4662261a919b26eb44943a8002f14f51ba5). Inspected the README, LICENSE status and `adapters/dig/serve.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
