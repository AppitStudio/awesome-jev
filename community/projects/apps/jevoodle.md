# Jevoodle by Eventum (drawing game where Jev guesses your sketch while you draw)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Draw a word and watch Jev's guesses change as you draw. Modes include six-word classic rounds, a shared daily set with a leaderboard, Beat Jev (race Jev's recorded recognition time on Quick, Draw! sketches), Teach Jev a word from three examples, and challenges you send to a friend.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/EventumAI/jevoodle) |
| Tags | `Open source` · `Free` |
| Product homepage | [Product homepage](https://www.jevoodle.com) |
| Pricing and access | Free to play at [jevoodle.com](https://www.jevoodle.com) (no sign-in seen on 2026-12-17). Self-hosting is a free MIT source build; real play then makes paid Jev calls on your own TypeSafe key. |
| Jev evidence | [`server/jevoodle/jev.py`](https://github.com/EventumAI/jevoodle/blob/a15e0adda09eb27578910d2faeb0be635be373ce/server/jevoodle/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Eventum describes itself as a TypeSafe implementation partner. |
| Maintainer | [EventumAI](https://github.com/EventumAI) (Eventum, which describes itself as a TypeSafe implementation partner). Independently curated. |
| Format | Web game (Next.js front end + Python server) |
| Platform and availability | Browser (hosted at jevoodle.com); self-hostable with Node.js 20.9+ and Python 3.12. |
| Jev's role | Recognizer: the server renders your strokes as an image and asks Jev a Choice question over the deck's words up to four times a second; for taught words it compares against your example drawings. |
| Requirements | To play: a browser. To self-host: Node.js 20.9+, pnpm, Python 3.12, uv and a TypeSafe key (server side only). |
| License | [MIT](https://github.com/EventumAI/jevoodle/blob/a15e0adda09eb27578910d2faeb0be635be373ce/LICENSE) |

## When to use

- You want a quick, playful way to see Jev's image judgments change as input arrives.
- Mismatch: if you don't want your drawings stored; the site says drawings are saved and may be shown to other players.

## How it works

`server/jevoodle/jev.py` sends the rendered drawing and the deck's words to TypeSafe as one Choice question per look. The page's built-in mock simulates answers for local development and does not run Jev. Integration evidence: [`server/jevoodle/jev.py`](https://github.com/EventumAI/jevoodle/blob/a15e0adda09eb27578910d2faeb0be635be373ce/server/jevoodle/jev.py).

## Get started

Play in the browser, or run the page with its mock and then the server with your key.

```sh
cd web && pnpm install && pnpm dev          # mock mode, no key
cd server && uv sync
export TYPESAFE_API_KEY=...
uv run uvicorn jevoodle.app:create_app --factory --host 127.0.0.1 --port 8080
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Play: [www.jevoodle.com](https://www.jevoodle.com)
- Server configuration: [github.com/EventumAI/jevoodle/blob/a15e0adda09eb27578910d2faeb0be635be373ce/server/README.md](https://github.com/EventumAI/jevoodle/blob/a15e0adda09eb27578910d2faeb0be635be373ce/server/README.md)

## Limits and data handling

Drawings are saved with a random player ID and may be shown to other players or anyone with a shared link (per the site). Self-hosted real play is billed to your key. Eventum also maintains other listed Jev projects.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit a15e0adda09e](https://github.com/EventumAI/jevoodle/tree/a15e0adda09eb27578910d2faeb0be635be373ce). Inspected the README, LICENSE and `server/jevoodle/jev.py` at the pinned commit and loaded the jevoodle.com home page (HTTP 200); no game was played on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
