# Yenilik Algoritması by tkara55 (a Turkish terminal decision game where you work a software problem through TRIZ steps while Jev chooses in parallel)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A Ruby 3.4 terminal game in Turkish for software engineers. You describe a problem in free text, then choose the problem type, the contradiction (what breaks when you fix it) and a TRIZ solution from the contradiction matrix. At each step Jev answers the same choice in a background thread with calibrated probabilities, and a coloured report card at the end compares your picks with the model's distribution, with points, penalties, badges and a latency note. Without a key it fails closed: model steps are marked unavailable and no fake answers are produced.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tkara55/yenilik-algoritmasi) |
| Maintainer | [tkara55](https://github.com/tkara55). Independently curated. |
| Format | Ruby CLI (standard library only) |
| Requirements | Ruby 3.4 and an OpenRouter API key (Jev is called as `typesafe/jev-1.14`; override with `JEV_MODEL`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/yenilik/decision_client.rb`](https://github.com/tkara55/yenilik-algoritmasi/blob/f14c7c8008ecd7c55e97501b9514939925cb2b25/lib/yenilik/decision_client.rb) at the pinned commit. |

## When to use

- Turkish-speaking engineers who want to practise TRIZ-style problem framing against a model's calibrated choices.
- Mismatch: non-Turkish speakers; the interface is Turkish only.

## How it works

`lib/yenilik/decision_client.rb` posts each step's options as a `choice` question to OpenRouter's Decisions API with `typesafe/jev-1.14` and returns the probabilities to `lib/yenilik/game.rb`, which scores your choice against the model's. Integration evidence: [`lib/yenilik/decision_client.rb`](https://github.com/tkara55/yenilik-algoritmasi/blob/f14c7c8008ecd7c55e97501b9514939925cb2b25/lib/yenilik/decision_client.rb).

## Get started

Set your OpenRouter key and run the game; the tests run offline.

```sh
git clone https://github.com/tkara55/yenilik-algoritmasi.git && cd yenilik-algoritmasi
export OPENROUTER_API_KEY=sk-or-...
ruby yenilik.rb
rake test   # offline
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Game flow: [github.com/tkara55/yenilik-algoritmasi/blob/f14c7c8008ecd7c55e97501b9514939925cb2b25/lib/yenilik/game.rb](https://github.com/tkara55/yenilik-algoritmasi/blob/f14c7c8008ecd7c55e97501b9514939925cb2b25/lib/yenilik/game.rb)
- Tests: [github.com/tkara55/yenilik-algoritmasi/tree/f14c7c8008ecd7c55e97501b9514939925cb2b25/test](https://github.com/tkara55/yenilik-algoritmasi/tree/f14c7c8008ecd7c55e97501b9514939925cb2b25/test)

## Limits and data handling

Your problem description and each step's options go to OpenRouter and TypeSafe. Scores compare you with the model's distribution, not with a correct answer. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit f14c7c8008ec](https://github.com/tkara55/yenilik-algoritmasi/tree/f14c7c8008ecd7c55e97501b9514939925cb2b25). Inspected the README, the repository root (no licence file) and `lib/yenilik/decision_client.rb` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
