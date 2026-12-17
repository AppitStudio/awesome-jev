# JEV Merge by fdu-me-ztr (four versions of Jev playing a 5×5 2048 variant, from raw moves to lookahead and replay)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A write-up and code for getting Jev, which picks one direction per move, to reach 2048 on a 5×5 board with a fixed obstacle. V1 gives Jev only the board and rules (best tile 128), V2 adds strategy hints (256), V3 has Python simulate each move's future before Jev chooses (2048 in 960 moves), and V4 adds step logs, replay and a decision panel. README in Chinese.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/fdu-me-ztr/Jev-plays-2048-game) |
| Maintainer | [fdu-me-ztr](https://github.com/fdu-me-ztr). Independently curated. |
| Format | Python scripts (four versions) + write-up |
| Requirements | Python 3 with pygame and requests, and a TypeSafe key in `TYPESAFE_API_KEY` (only the Jev modes make billed calls). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`JEV_Merge_V4/jev_agent.py`](https://github.com/fdu-me-ztr/Jev-plays-2048-game/blob/8e04f82404895051b687bf83f830d195b611284d/JEV_Merge_V4/jev_agent.py) at the pinned commit. |

## When to use

- You want a worked example of improving a decision-model agent step by step with code-side lookahead.
- Mismatch: if you need a general game-playing framework.

## How it works

Each version's `jev_agent.py` posts the board and legal moves to `api.typesafe.ai/v1/systemone` and plays the chosen direction; V3 and V4 add a Python lookahead whose results go into the question. Integration evidence: [`JEV_Merge_V4/jev_agent.py`](https://github.com/fdu-me-ztr/Jev-plays-2048-game/blob/8e04f82404895051b687bf83f830d195b611284d/JEV_Merge_V4/jev_agent.py).

## Get started

Install the requirements and run a version's agent with your key.

```sh
git clone https://github.com/fdu-me-ztr/Jev-plays-2048-game
cd Jev-plays-2048-game/JEV_Merge_V4
pip install pygame requests
export TYPESAFE_API_KEY=...
python main.py   # manual by default; press J for Jev to play, N for one Jev move
python test_local.py   # offline self-test, no API
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Write-up: [github.com/fdu-me-ztr/Jev-plays-2048-game/blob/8e04f82404895051b687bf83f830d195b611284d/README.md](https://github.com/fdu-me-ztr/Jev-plays-2048-game/blob/8e04f82404895051b687bf83f830d195b611284d/README.md)

## Limits and data handling

Results are the author's single runs; the V4 replay records a human-assisted clear, per the README. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit 8e04f8240489](https://github.com/fdu-me-ztr/Jev-plays-2048-game/tree/8e04f82404895051b687bf83f830d195b611284d). Inspected the README, repository root (no LICENSE file) and `JEV_Merge_V4/jev_agent.py` at the pinned commit; not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
