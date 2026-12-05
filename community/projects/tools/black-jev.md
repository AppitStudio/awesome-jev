# Black Jev by Marcin Sieradzki (Jev plays six-deck blackjack against a simulated dealer, one move every 3 seconds while someone watches)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A web page where Jev plays Las Vegas Strip blackjack on a 3D three.js table. At each decision the server asks Jev to pick one of the legal moves from the hand, the dealer's upcard and the bankroll, and the page shows a bar per option; the shared bankroll and round history live in Upstash, so every viewer sees the same game, and nothing is played or spent when no tab is open. Without a key a basic-strategy stand-in plays instead.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/marcin-sieradzki/black-jev) |
| Maintainer | [Marcin Sieradzki](https://github.com/marcin-sieradzki). Independently curated. |
| Format | Vite + TypeScript web app with Vercel functions |
| Requirements | Node.js; optional `TYPESAFE_API_KEY` and Upstash Redis credentials (in-memory Redis and a stand-in player otherwise). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/engine/jev.ts`](https://github.com/marcin-sieradzki/black-jev/blob/8dec88ba8c80c7f537401e45b775787f30dfcfea/src/engine/jev.ts) at the pinned commit. |

## When to use

- Developers who want a playful, inspectable example of Jev choosing among legal actions, with probabilities shown per move.
- Mismatch: gambling or strategy advice; it is a simulation with no real money.

## How it works

`src/engine/jev.ts` posts the hand state and legal moves to `https://api.typesafe.ai/v1/systemone` (`jev-latest`) from the server, so the key never reaches the browser; `server/round.ts` plays and saves each round. Integration evidence: [`src/engine/jev.ts`](https://github.com/marcin-sieradzki/black-jev/blob/8dec88ba8c80c7f537401e45b775787f30dfcfea/src/engine/jev.ts).

## Get started

Run it locally with the stand-in, then add keys to use the real Jev.

```sh
git clone https://github.com/marcin-sieradzki/black-jev && cd black-jev
npm install
npm run dev       # http://localhost:5173
# add TYPESAFE_API_KEY (+ Upstash) to .env.local for real Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Code map and routes: [github.com/marcin-sieradzki/black-jev/blob/8dec88ba8c80c7f537401e45b775787f30dfcfea/README.md](https://github.com/marcin-sieradzki/black-jev/blob/8dec88ba8c80c7f537401e45b775787f30dfcfea/README.md)
- Glossary: [github.com/marcin-sieradzki/black-jev/blob/8dec88ba8c80c7f537401e45b775787f30dfcfea/GLOSSARY.md](https://github.com/marcin-sieradzki/black-jev/blob/8dec88ba8c80c7f537401e45b775787f30dfcfea/GLOSSARY.md)

## Limits and data handling

Hand states go to TypeSafe when a key is set. Play-money simulation only. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit 8dec88ba8c80](https://github.com/marcin-sieradzki/black-jev/tree/8dec88ba8c80c7f537401e45b775787f30dfcfea). Inspected the README, licence status (no licence file) and `src/engine/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
