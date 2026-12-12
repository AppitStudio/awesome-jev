# Gillestugan mot Jev by Mikael Holmgren (party game where the room tries to out-guess Jev's yes/no predictions on Christmas claims)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A hackathon party game: each person answers yes or no to a contested Christmas claim ("A James Bond film is a Christmas movie"), then Jev is asked live how likely a random person in the room is to say yes. A wrong prediction scores for the room, a right one for Jev, and the page shows the score, the biggest upset and the response time.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mikamikaze/gillestugan-mot-jev) |
| Maintainer | [Mikael Holmgren (mikamikaze)](https://github.com/mikamikaze). Independently curated. |
| Format | Python standard-library server + single HTML page |
| Requirements | Python 3.8+ and a browser; an OpenRouter key for live answers (cached answers work without one). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`fetch.py`](https://github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/fetch.py) at the pinned commit. |

## When to use

- A short, social demo of what a calibrated yes/no prediction is (and is not) in front of a group.
- Mismatch: measuring calibration. The README notes there is one yes/no per claim and the claims are hand-picked.

## How it works

`server.py` holds the key and posts one `noul` question per claim to OpenRouter's Decisions API (`typesafe/jev-1.13`), with the room described in general terms in `state`; `fetch.py` refreshes the cached answers in `results.json`. If Jev does not answer within five seconds the page falls back to the cached answer and marks it. Integration evidence: [`fetch.py`](https://github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/fetch.py).

## Get started

Copy `.env.example` to `.env` with an OpenRouter key, test one claim, then start the local server.

```sh
git clone https://github.com/mikamikaze/gillestugan-mot-jev.git && cd gillestugan-mot-jev
cp .env.example .env   # OPENROUTER key
python fetch.py --test
python server.py   # http://127.0.0.1:8000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Claims: [github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/statements.json](https://github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/statements.json)
- Cached Jev answers: [github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/results.json](https://github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/results.json)
- Local server holding the key: [github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/server.py](https://github.com/mikamikaze/gillestugan-mot-jev/blob/d2c64c4ae1d2850d30ec844f800d85c372e17aec/server.py)

## Limits and data handling

No licence file on the reviewed commit. Player names stay in the browser's localStorage and are never sent to Jev; only the claim and a general description of the room go to OpenRouter and TypeSafe. The response time includes network and OpenRouter, not just Jev's inference. Swedish claims and UI.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit d2c64c4ae1d2](https://github.com/mikamikaze/gillestugan-mot-jev/tree/d2c64c4ae1d2850d30ec844f800d85c372e17aec). Inspected the README, the repository root (no licence file) and `fetch.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
