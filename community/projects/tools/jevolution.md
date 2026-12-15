# Jevolution by atbender (browser game: Jev hunts the hidden TypeSafe logo, evolves look-alike fakes, then you try to beat its recorded picks)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

An entry for the hidden-TypeSafe-logo challenge on X turned into a game. Code finds candidate shapes, Jev verifies the real logo, a loop evolves fake logos that Jev finds hardest to tell apart, and the player races Jev's recorded decisions on 3×3 boards. The playable site and offline build need no key; all Jev answers are archived in the repo.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/atbender/jevolution) |
| Maintainer | [atbender](https://github.com/atbender). Independently curated. |
| Format | JavaScript browser game with Node scripts |
| Requirements | Node.js 22.17+ to build. Playing needs nothing; new live runs need `OPENROUTER_API_KEY` (Jev through OpenRouter's Decisions API). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.js`](https://github.com/atbender/jevolution/blob/6a71f20f735f4a5ee7d6df42749dac0375bc8cf3/jev.js) at the pinned commit. |

## When to use

- You want a fun, inspectable example of Jev picking between image options, including where it gets fooled.
- Mismatch: a reusable library; it is a game built around one puzzle.

## How it works

`jev.js` sends image options to Jev through OpenRouter's Decisions API and records each Choice with its probabilities. `hunt`, `evolve` and `arena` scripts do a dry run by default and only call Jev with `--live`; the game itself replays the archived decisions in `data/`. Integration evidence: [`jev.js`](https://github.com/atbender/jevolution/blob/6a71f20f735f4a5ee7d6df42749dac0375bc8cf3/jev.js).

## Get started

Play the [hosted game](https://atbender.github.io/jevolution/) or build the offline copy.

```sh
git clone https://github.com/atbender/jevolution.git
cd jevolution
npm ci
npm run build   # then open dist/index.html
npm test
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Play: [atbender.github.io/jevolution/](https://atbender.github.io/jevolution/)
- Archived tournament data: [github.com/atbender/jevolution/blob/6a71f20f735f4a5ee7d6df42749dac0375bc8cf3/data/league.json](https://github.com/atbender/jevolution/blob/6a71f20f735f4a5ee7d6df42749dac0375bc8cf3/data/league.json)
- Original challenge post: [x.com/prodnotgod/status/2132626327610278035](https://x.com/prodnotgod/status/2132626327610278035)

## Limits and data handling

The author reports 104 archived OpenRouter calls costing about $0.017 in total; there is no model cost per play. Live runs consume OpenRouter credit. No LICENSE file, so the code is readable but not open-source licensed. TypeSafe's name and mark belong to TypeSafe AI.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 6a71f20f735f](https://github.com/atbender/jevolution/tree/6a71f20f735f4a5ee7d6df42749dac0375bc8cf3). Inspected the README, LICENSE status and `jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
