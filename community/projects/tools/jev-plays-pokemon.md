# Jev plays Pokémon by Anas Khan (Jev picks every move and switch in Gen 3 Pokémon battles, on Showdown or a real FireRed ROM)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A demo where Jev battles the FireRed Elite Four. Each turn the host reads the battle state (HP, types, moves, stats, the opposing roster) from Pokémon Showdown or from emulator RAM, offers Jev only the legal moves and switches, and plays its answer; an illegal answer stops the battle. The README reports five Showdown wins through the Elite Four and Champion in 63 decisions for about $0.009, and a level-40 run on the real ROM with a live dashboard and replay.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anxkhn/JevPlaysPokemon) |
| Maintainer | [Anas Khan](https://github.com/anxkhn). Independently curated. |
| Format | Node.js runner + Python mGBA emulator bridge + web dashboard |
| Requirements | Node.js (via nvm) and a TypeSafe API key; for the ROM path, an Apple Silicon Mac with mGBA, ffmpeg, uv and your own FireRed v1.1 ROM (none is included). |
| License | [GPL-3.0](https://github.com/anxkhn/JevPlaysPokemon/blob/38bef2739e4f01ba8b4e276ccaf95cf1ea506452/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/GitTrend0x/status/2129206821864780130)). |
| Jev evidence | [`jev.js`](https://github.com/anxkhn/JevPlaysPokemon/blob/38bef2739e4f01ba8b4e276ccaf95cf1ea506452/jev.js) at the pinned commit. |

## When to use

- Developers who want a small, readable example of Jev choosing among legal game actions from structured state, with results and a replay to compare against.
- Mismatch: a general Pokémon bot; it targets Gen 3 battles and the ROM path is macOS-only.

## How it works

`jev.js` sends the turn state and the legal actions to `https://api.typesafe.ai/v1/systemone` as one Choice question and validates the returned action and probabilities; `battle.js` drives Showdown and `emulator.py` reads and writes the ROM battle. Integration evidence: [`jev.js`](https://github.com/anxkhn/JevPlaysPokemon/blob/38bef2739e4f01ba8b4e276ccaf95cf1ea506452/jev.js).

## Get started

Start with text battles on Pokémon Showdown, which need no ROM.

```sh
git clone https://github.com/anxkhn/JevPlaysPokemon && cd JevPlaysPokemon
nvm install && nvm use
npm ci
cp .env.example .env   # add TYPESAFE_API_KEY
npm start -- --opponent all
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results: [github.com/anxkhn/JevPlaysPokemon/blob/38bef2739e4f01ba8b4e276ccaf95cf1ea506452/RESULTS.md](https://github.com/anxkhn/JevPlaysPokemon/blob/38bef2739e4f01ba8b4e276ccaf95cf1ea506452/RESULTS.md)
- Architecture: [github.com/anxkhn/JevPlaysPokemon/blob/38bef2739e4f01ba8b4e276ccaf95cf1ea506452/ARCHITECTURE.md](https://github.com/anxkhn/JevPlaysPokemon/blob/38bef2739e4f01ba8b4e276ccaf95cf1ea506452/ARCHITECTURE.md)

## Limits and data handling

Battle state goes to TypeSafe each turn. You must supply your own legally obtained ROM for the emulator path. Results are the maintainer's kept runs (see RESULTS.md); the README does not claim a full level-40 clear.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 38bef2739e4f](https://github.com/anxkhn/JevPlaysPokemon/tree/38bef2739e4f01ba8b4e276ccaf95cf1ea506452). Inspected the README, LICENSE and `jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
