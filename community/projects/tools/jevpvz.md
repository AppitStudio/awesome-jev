# JevPvz by isKEKE (reads Plants vs. Zombies game state on Windows and lets a Jev decision loop play)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Reads the state of a local Plants vs. Zombies 1.0.0.1051 game on Windows, shows it in a local dashboard, and can control the game through semantic actions or an asynchronous Jev decision loop with a recorded trace. A capability report explains where Jev's strategy worked and where it struggled.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/isKEKE/JevPvz) |
| Maintainer | [isKEKE](https://github.com/isKEKE). Independently curated. |
| Format | Python CLI + local web dashboard (Windows) |
| Requirements | Windows, Python 3.12 with uv, your own copy of the x86 Plants vs. Zombies 1.0.0.1051 executable (hash-checked), a TypeSafe API key and HTTP(S) proxy settings in `.env` for `jev-loop`. |
| License | [PolyForm Noncommercial 1.0.0 (source available, non-commercial use only)](https://github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev/loop.py`](https://github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/jev/loop.py) at the pinned commit. |

## When to use

- Studying a real-time decision loop on a fixed game, with traces and a written report of what went wrong.
- Mismatch: other game versions, or commercial use (the licence is non-commercial).

## How it works

`game/reader.py` reads the game's memory into a normalised State; `jev/questions.py` turns it into typed questions, `jev/client.py` calls TypeSafe (`jev-latest` by default), and `jev/loop.py` runs the asynchronous decide-and-act loop, sending inputs through `actions/executor.py` and writing a JSONL trace the dashboard can replay. Integration evidence: [`jev/loop.py`](https://github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/jev/loop.py).

## Get started

Install with uv, check the game, view the state dashboard, then configure `.env` and run the loop.

```sh
git clone https://github.com/isKEKE/JevPvz.git && cd JevPvz
uv sync
uv run python main.py probe
uv run python main.py serve        # http://127.0.0.1:8765/
uv run python main.py jev-loop --trace-file .log/jev-run.jsonl
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev capability report: [github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/docs/jev-capability-analysis.en.md](https://github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/docs/jev-capability-analysis.en.md)
- Architecture: [github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/docs/architecture.md](https://github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/docs/architecture.md)
- Questions: [github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/jev/questions.py](https://github.com/isKEKE/JevPvz/blob/5af84ad01e8e603964d5787a6f37cfa754515e80/jev/questions.py)

## Limits and data handling

Source available under the PolyForm Noncommercial License 1.0.0, not an OSI open-source licence. `action`, `jev-loop` and the dashboard START button send input to the game and read process memory; supports only the hash-checked 1.0.0.1051 executable. Game state goes to TypeSafe through the configured proxy.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 5af84ad01e8e](https://github.com/isKEKE/JevPvz/tree/5af84ad01e8e603964d5787a6f37cfa754515e80). Inspected the README, LICENSE and `jev/loop.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
