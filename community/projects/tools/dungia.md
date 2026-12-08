# Dungia by Victor Santos (a Portuguese solo D&D phone app where Gemini is the Dungeon Master and optional Jev keeps it to the rules guide)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

An Expo / React Native app, in Portuguese, for solo D&D with Gemini as the Dungeon Master, 100 ready-made stories and AI-assisted story creation. With an optional Jev key, each turn Jev first reads the whole rules guide and picks the sections that matter for the scene, so Gemini receives only those, then checks Gemini's reply against the full guide; if the reply strays or Jev fails, the turn is redone with the full guide. The README estimates about US$0.0014 of Jev credit per turn and says the thresholds are not yet calibrated with real games.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vicsantus/DungIA) |
| Maintainer | [Victor Santos](https://github.com/vicsantus). Independently curated. |
| Format | Mobile app source (Expo / React Native, TypeScript) |
| Requirements | Node.js, Expo Go on a phone, a Gemini API key, and optionally a TypeSafe key for Jev; account sync needs your own Supabase project. |
| License | [MIT](https://github.com/vicsantus/DungIA/blob/554afd9f121374e943341fee2929a44e08b4d435/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/vicsantus/DungIA/blob/554afd9f121374e943341fee2929a44e08b4d435/src/jev.ts) at the pinned commit. |

## When to use

- Portuguese-speaking players and hobbyists who want a solo tabletop game and an example of Jev guarding an LLM's output against a rules document.
- Mismatch: English-only users; the app and stories are in Portuguese.

## How it works

`src/jev.ts` posts the guide and the scene to `https://api.typesafe.ai/v1` with model `jev-latest`, once to select guide sections and once to check the Dungeon Master's reply; the key is validated against `/models` in the Config tab. Integration evidence: [`src/jev.ts`](https://github.com/vicsantus/DungIA/blob/554afd9f121374e943341fee2929a44e08b4d435/src/jev.ts).

## Get started

Install dependencies, start Expo, scan the QR code with Expo Go, then paste your Gemini key (and optionally your Jev key) in Config.

```sh
git clone https://github.com/vicsantus/DungIA && cd DungIA
npm install
npx expo start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/vicsantus/DungIA/blob/554afd9f121374e943341fee2929a44e08b4d435/src/jev.ts](https://github.com/vicsantus/DungIA/blob/554afd9f121374e943341fee2929a44e08b4d435/src/jev.ts)
- Rules guide: [github.com/vicsantus/DungIA/tree/554afd9f121374e943341fee2929a44e08b4d435/guia](https://github.com/vicsantus/DungIA/tree/554afd9f121374e943341fee2929a44e08b4d435/guia)

## Limits and data handling

Game turns and the rules guide are sent to Google (Gemini) and, if enabled, to TypeSafe. On Gemini's free tier Google may use the conversations to improve its products. Keys are stored in your own Supabase project when you sign in. Jev thresholds are uncalibrated by the author's own account.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 554afd9f1213](https://github.com/vicsantus/DungIA/tree/554afd9f121374e943341fee2929a44e08b4d435). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
