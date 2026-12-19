# pokemon-red-jev

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Local Pokémon Red agent on PyBoy pairing an optional LLM short-goal planner with a Jev `Choice` action-selection loop and verified game-state checks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/argval/pokemon-red-jev) |
| Maintainer | [argval](https://github.com/argval). Independently curated. |
| Format | Python PyBoy game agent and local dashboard (GPL-2.0) |
| Requirements | Python 3.10+, PyBoy, a user-supplied Pokémon Red ROM, `TYPESAFE_API_KEY`, and an optional OpenAI-compatible/Codex/Cursor planner. |
| License | [GPL-2.0](https://github.com/argval/pokemon-red-jev/blob/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/pokemon_red_jev/models.py`](https://github.com/argval/pokemon-red-jev/blob/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5/src/pokemon_red_jev/models.py) at the pinned commit. |

## When to use

- You want a concrete game-playing architecture that separates strategic goal planning (LLM or built-in story goals) from per-step action selection (Jev).
- You want to inspect how probability-backed action fallback works when repeated actions fail to advance game state.

## How it works

A planner (OpenAI-compatible LLM, Codex/Cursor CLI, or built-in story goals) sets one validated short-term goal while `Jev` (`src/pokemon_red_jev/models.py`) chooses the next available game action via `Choice` questions in `src/pokemon_red_jev/agent.py`; Python executes inputs in PyBoy and verifies progress directly from emulator memory. Integration evidence: [`src/pokemon_red_jev/models.py`](https://github.com/argval/pokemon-red-jev/blob/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5/src/pokemon_red_jev/models.py).

## Get started

Clone the repository, install dependencies, provide your own legally obtained Pokémon Red ROM and `TYPESAFE_API_KEY`, and run the CLI.

```sh
git clone https://github.com/argval/pokemon-red-jev.git
cd pokemon-red-jev
pip install -e .
python -m pokemon_red_jev --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev Choice client and rate limiter: [github.com/argval/pokemon-red-jev/blob/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5/src/pokemon_red_jev/models.py](https://github.com/argval/pokemon-red-jev/blob/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5/src/pokemon_red_jev/models.py)
- Action loop with probability fallback: [github.com/argval/pokemon-red-jev/blob/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5/src/pokemon_red_jev/agent.py](https://github.com/argval/pokemon-red-jev/blob/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5/src/pokemon_red_jev/agent.py)

## Limits and data handling

Requires a user-supplied Pokémon Red ROM (not included). When an external LLM planner is enabled, planner costs are separate from TypeSafe Jev calls.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 3e4e5dafc9d0](https://github.com/argval/pokemon-red-jev/tree/3e4e5dafc9d0ab4a314e3a764d946cf4c61aa5c5). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
