# ChessWithJev by iamvineeth23 (desktop chess app to test how well Jev picks moves, with Stockfish analysis)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A NiceGUI desktop chess app for seeing how good Jev is at chess decisions. Jev rates every legal move as a Choice and plays the top one. Play it as a human, or against Stockfish, random moves or Jev itself; compare each move with Stockfish; export PGN; and plot Jev's confidence against centipawn loss.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/iamvineeth23/ChessWithJev) |
| Maintainer | [iamvineeth23](https://github.com/iamvineeth23) (Vineeth Bharadwaj). Independently curated. |
| Format | Python desktop app (NiceGUI, Python 3.12+) |
| Requirements | Python 3.12+, Stockfish on `PATH`, and `JEV_API_KEY` (a TypeSafe key) when Jev is one of the players. |
| License | [MIT](https://github.com/iamvineeth23/ChessWithJev/blob/3066c89714b7b97e0ec5d157d0d33a00db16cbf7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/game/controller.py`](https://github.com/iamvineeth23/ChessWithJev/blob/3066c89714b7b97e0ec5d157d0d33a00db16cbf7/src/game/controller.py) at the pinned commit. |

## When to use

- You want to watch Jev play chess and measure its confidence against Stockfish's evaluation.
- Mismatch: if you want a strong chess engine; this is a hobby evaluation app.

## How it works

`GameController.play_jev_move` generates the legal moves for the current position and asks Jev one Choice question through the official `typesafe-sdk` client, rejects an illegal pick, and logs Jev's confidence and its top 5 moves with probabilities for later analysis. Integration evidence: [`src/game/controller.py`](https://github.com/iamvineeth23/ChessWithJev/blob/3066c89714b7b97e0ec5d157d0d33a00db16cbf7/src/game/controller.py).

## Get started

Clone, run the setup script (it installs Stockfish on macOS or Debian/Ubuntu), set your key and launch.

```sh
git clone https://github.com/iamvineeth23/ChessWithJev && cd ChessWithJev
bash scripts/setup.sh
export JEV_API_KEY=...
.venv/bin/chess
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Confidence plots script: [github.com/iamvineeth23/ChessWithJev/blob/3066c89714b7b97e0ec5d157d0d33a00db16cbf7/scripts/plot_jev_analysis.py](https://github.com/iamvineeth23/ChessWithJev/blob/3066c89714b7b97e0ec5d157d0d33a00db16cbf7/scripts/plot_jev_analysis.py)

## Limits and data handling

Hobby project; the author says Linux support is untested and issues may get slow responses. Each Jev move is a billed request.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 3066c89714b7](https://github.com/iamvineeth23/ChessWithJev/tree/3066c89714b7b97e0ec5d157d0d33a00db16cbf7). Inspected the README, LICENSE and `src/game/controller.py` at the pinned commit; the app was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
