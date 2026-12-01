# SMB with Jev by EHone (Korean experiment where Jev plays Super Mario Bros. through a C++ port; the README says Jev alone could not clear the game)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Korean write-up and code for getting Jev to play Super Mario Bros. through a patched SuperMarioBros-C build. Each decision the engine previews every action on a save state, drops actions that kill Mario when a safe one exists, adds route search and hard-coded maze and 8-4 pipe hints, and Jev picks from what is left. The README is candid that the 32 cleared levels came from this scaffolding, not from Jev on its own. You must supply your own ROM.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/EHone5561/SMB-with-Jev) |
| Maintainer | [EHone5561](https://github.com/EHone5561). Independently curated. |
| Format | Python agent plus a patched C++ emulator build (Windows scripts) |
| Requirements | Windows with MSYS2 (gcc, CMake, SDL2, Boost); Python 3; your own legally obtained ROM; a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`agent/jev_agent.py`](https://github.com/EHone5561/SMB-with-Jev/blob/0786275dc8842f8e6224e791ed2022a009b4f688/agent/jev_agent.py) at the pinned commit. |

## When to use

- Anyone curious how much scaffolding a decision model needs to act in a real-time game.
- Mismatch: evidence that Jev can play platformers unaided; the README concludes it cannot.

## How it works

`agent/jev_agent.py` sends the described game state and the pre-screened action list to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`) for each decision, about 50 to 200 calls a level. Integration evidence: [`agent/jev_agent.py`](https://github.com/EHone5561/SMB-with-Jev/blob/0786275dc8842f8e6224e791ed2022a009b4f688/agent/jev_agent.py).

## Get started

Install the MSYS2 packages, run `setup.bat` to build the patched port, add your ROM and TypeSafe key, then play one level.

```sh
git clone https://github.com/EHone5561/SMB-with-Jev && cd SMB-with-Jev
setup.bat
copy .env.example .env   # TYPESAFE_API_KEY
cd agent && python jev_agent.py --start 1-1 --lives 3 --live
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results and conclusion (README, Korean): [github.com/EHone5561/SMB-with-Jev#readme](https://github.com/EHone5561/SMB-with-Jev#readme)

## Limits and data handling

Game-state text goes to TypeSafe on every decision. No ROM is included. Windows-only scripts. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 0786275dc884](https://github.com/EHone5561/SMB-with-Jev/tree/0786275dc8842f8e6224e791ed2022a009b4f688). Inspected the README, licence status (no licence file) and `agent/jev_agent.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
