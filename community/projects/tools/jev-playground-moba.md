# jev-playground-moba by mizchi (MoonBit playground where Jev plays headless 3v3 and 5v5 MOBAs, including Jev-vs-Jev matches, with written reports)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Split out of mizchi's jev-playground: headless MOBA simulators written in MoonBit where Jev controls the heroes. The 3v3 mode has two lanes, a jungle and fog of war; the 5v5 mode adds three lanes, river, levels, items, skills, objectives, minions and wards. Modes include Jev against scripted teams, Jev-vs-Jev in independent processes with fog wired per side, Jev drafting team compositions, comeback scenarios, terminal and browser replays, and offline arenas and tournaments that need no key. Japanese README with numbered experiment reports on what worked.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mizchi/jev-playground-moba) |
| Maintainer | [Kotaro Chikuba (mizchi)](https://github.com/mizchi). Independently curated. |
| Format | MoonBit CLI tools (native target) and a browser replay page |
| Requirements | MoonBit toolchain (`moon` 0.1.20260915+); a TypeSafe API key for Jev matches (tests, dry runs, arena and tournament modes need none). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/client.mbt`](https://github.com/mizchi/jev-playground-moba/blob/e6d9effdab30dd5f5127e474060366d12e7cdaed/lib/client.mbt) at the pinned commit. |

## When to use

- Developers curious how a decision model handles real-time team strategy, with the experiment write-ups to read.
- Mismatch: a playable game for people; it is headless.

## How it works

`lib/client.mbt` is a MoonBit client for `GET /v1/models` and `POST /v1/systemone` with Noul, Choice and Score questions; the `moba` and `moba5` packages turn each game tick into typed questions for Jev. Integration evidence: [`lib/client.mbt`](https://github.com/mizchi/jev-playground-moba/blob/e6d9effdab30dd5f5127e474060366d12e7cdaed/lib/client.mbt).

## Get started

Set your key, fetch dependencies, then run a 3v3 match.

```sh
git clone https://github.com/mizchi/jev-playground-moba && cd jev-playground-moba
export TYPESAFEAI_API_KEY=...
moon update
moon run --target native cmd/moba -- --a jev --b scripted
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Experiment reports (Japanese): [github.com/mizchi/jev-playground-moba/tree/main/docs](https://github.com/mizchi/jev-playground-moba/tree/main/docs)

## Limits and data handling

Game state goes to TypeSafe on every Jev decision, which adds up over a full match. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit e6d9effdab30](https://github.com/mizchi/jev-playground-moba/tree/e6d9effdab30dd5f5127e474060366d12e7cdaed). Inspected the README, licence status (no licence file) and `lib/client.mbt` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
