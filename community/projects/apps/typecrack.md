# Typecrack by jevplay.games (two-leg Mastermind-style code-breaking duel against Jev, with a server-authoritative backend and replay verification)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Browser game: four positions, six symbols, ten guesses. You break a code the server generated, then Jev breaks yours, and the lower codebreaking cost wins. On Jev's turns code first minimax-filters the candidate guesses and Jev picks one from that shortlist. The server holds secrets and feedback, commits to codes with salted hashes and can replay matches to verify them. Without a TypeSafe key the opponent is a local solver that is always labelled "not Jev" and never ranked.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jevplay-games/jev-mastermind) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/jevplay-games/jev-mastermind#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-01. |
| Jev evidence | [`server/jev.js`](https://github.com/jevplay-games/jev-mastermind/blob/af74ea3a1b329c65d7a99f34941779f731b74b32/server/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [jevplay.games](https://github.com/jevplay-games). Independently curated. |
| Format | Node.js web app (Cloudflare Workers + D1/SQLite) |
| Platform and availability | Self-hosted web app: local Node dev server on 127.0.0.1:8787 or a Cloudflare Worker deployment; the README's hosted address did not resolve when checked on 2026-12-01. |
| Jev's role | Chooses each guess while breaking your code; code computes feedback, legality and scoring. |
| Requirements | Node.js 22.16+; a TypeSafe API key for real Jev play. |
| License | [MIT](https://github.com/jevplay-games/jev-mastermind/blob/af74ea3a1b329c65d7a99f34941779f731b74b32/LICENSE) |

## When to use

- Players and developers who want a small, inspectable game where every Jev move is a typed choice.
- Mismatch: ranked play on the local dev server; that needs a trusted deployment.

## How it works

`server/jev.js` posts the board history and the minimax-filtered candidate guesses as one Choice question to `https://api.typesafe.ai/v1/systemone`, and `validateChoice` checks Jev's pick before it is applied. Integration evidence: [`server/jev.js`](https://github.com/jevplay-games/jev-mastermind/blob/af74ea3a1b329c65d7a99f34941779f731b74b32/server/jev.js).

## Get started

Clone and start the local server, then add a TypeSafe key in `.env` to play real Jev.

```sh
git clone https://github.com/jevplay-games/jev-mastermind jev-typecrack && cd jev-typecrack
npm start   # http://127.0.0.1:8787
cp .env.example .env   # TYPESAFE_API_KEY, then restart
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Deployment guide: [github.com/jevplay-games/jev-mastermind/blob/main/docs/DEPLOYMENT.md](https://github.com/jevplay-games/jev-mastermind/blob/main/docs/DEPLOYMENT.md)

## Limits and data handling

Match state goes to TypeSafe on Jev turns. Ranked play and Discord identity need a trusted public deployment.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit af74ea3a1b32](https://github.com/jevplay-games/jev-mastermind/tree/af74ea3a1b329c65d7a99f34941779f731b74b32). Inspected the README, LICENSE and `server/jev.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
