# Morning Numbers by itashiki124 (Hacksgiving numbers-only market brief with no LLM; Jev only decides when to stay silent)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 agent on a Fly.io Sprite that writes a numbers-only morning brief (VIX, BTC, S&P 500, US 10Y with day-over-day changes) and commits it to its own repository through the GitHub connector. There is no LLM in the code: you can ask it questions and it answers with stored numbers, declining "why", "will" and "should" on the record. A word list decides first; Jev, as a second judge, decides whether a question asks for an opinion and the agent should stay silent.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/itashiki124/morning-numbers) |
| Tags | `Source available` · `Free` |
| Product homepage | [Product homepage](https://morning-numbers-b6tmd.sprites.app) |
| Pricing and access | Free public page; self-hosting needs your own Fly.io Sprite and connectors. Checked 2026-11-29. |
| Jev evidence | [`agent/pipeline.py`](https://github.com/itashiki124/morning-numbers/blob/29ceb4cc0906645f9e2eea88458ab67b1ae92cfb/agent/pipeline.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [itashiki124](https://github.com/itashiki124). Independently curated. |
| Format | Python agent |
| Platform and availability | Web page served from a Fly.io Sprite. |
| Jev's role | Optional second judge: Jev decides whether a question asks for an opinion so the agent declines; the brief itself never uses it. |
| Requirements | A Fly.io Sprite with GitHub and (optionally) TypeSafe connectors. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want market numbers without generated commentary.
- Mismatch: market analysis or advice; it refuses both by design.

## How it works

`agent/pipeline.py` posts the question to `/v1/systemone` through the Sprites TypeSafe connector (`TYPESAFE_GATEWAY_URL`, model `jev-latest`) and reads the Noul probability; it is off unless that gateway is set. Integration evidence: [`agent/pipeline.py`](https://github.com/itashiki124/morning-numbers/blob/29ceb4cc0906645f9e2eea88458ab67b1ae92cfb/agent/pipeline.py).

## Get started

Try the public page, or read the pipeline to run it on your own Sprite.

```sh
git clone https://github.com/itashiki124/morning-numbers && cd morning-numbers
# runs on a Fly.io Sprite; see README for connectors
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Archive of briefs: [github.com/itashiki124/morning-numbers/tree/main/archive](https://github.com/itashiki124/morning-numbers/tree/main/archive)

## Limits and data handling

Market data from public sources (Yahoo, Cboe). Questions typed on the public page are not stored, only matched words. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 29ceb4cc0906](https://github.com/itashiki124/morning-numbers/tree/29ceb4cc0906645f9e2eea88458ab67b1ae92cfb). Inspected the README and `agent/pipeline.py` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
