# chess-harness-jev

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Lichess chess bot written in C that picks each move with one TypeSafe Jev request listing every legal move as an option, with an evaluation of how well Jev plays.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AntimatterReactor/chess-harness-jev) |
| Maintainer | [AntimatterReactor](https://github.com/AntimatterReactor). Independently curated. |
| Format | C11 program with libcurl and yyjson, Apache-2.0 |
| Requirements | A C toolchain, libcurl and yyjson; a Lichess bot account token; a TypeSafe API key. |
| License | [Apache-2.0](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [main.c](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/main.c), [eval/jev.py](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/eval/jev.py) at the pinned commit. |

## When to use

- You want a small example of a game bot driven by one typed Jev choice per turn.
- You want to see how move annotations change Jev's chess play.

## How it works

main.c sends the board and the legal moves to `https://api.typesafe.ai`, with each move annotated by what it wins or loses; Jev returns one move with probabilities. eval/ holds the evaluation scripts. Integration evidence: [main.c](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/main.c), [eval/jev.py](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/eval/jev.py) at the pinned commit.

## Get started

Build with the Makefile as described in the README and set the Lichess and TypeSafe credentials. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/README.md)
- RESULTS.md: [RESULTS.md](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/RESULTS.md)
- Jev integration: [main.c](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/main.c)
- Jev integration: [eval/jev.py](https://github.com/AntimatterReactor/chess-harness-jev/blob/c9256d705f813fcdf3261401d59618c24f54efcb/eval/jev.py)

## Limits and data handling

RESULTS.md reports that Jev plays far better than random once moves are annotated, but no better than the project's own tactical check, and worse than random given only the board; these are the author's measurements. Games send board state to TypeSafe, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit c9256d705f81](https://github.com/AntimatterReactor/chess-harness-jev/tree/c9256d705f813fcdf3261401d59618c24f54efcb). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
