# Creature Forge

[All projects](../README.md) · [Web apps](README.md#web-apps)

Web app that turns a sentence describing a creature, or just an idea, into an animated 3D creature, with a view of every Jev decision that shaped it.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Amine-LG/jev-creature-forge) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [forge.aminelg.com](https://forge.aminelg.com/) — hosted version. |
| Pricing and access | Hosted ready-made creatures, dances, edits and downloads are free; new creatures on the hosted site are paid for by the author and have a daily limit. Running locally with your own Jev key has no daily limit, checked **2026-12-25**. |
| Jev evidence | Inspected [`backend/line.py`](https://github.com/Amine-LG/jev-creature-forge/blob/209c586054f20cccc16542af02df15be61f92cba/backend/line.py) and [`jev_lab/core.py`](https://github.com/Amine-LG/jev-creature-forge/blob/209c586054f20cccc16542af02df15be61f92cba/jev_lab/core.py) (TypeSafe client at `https://api.typesafe.ai`). |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Found via the creator's X post. |
| Maintainer | [Amine-LG](https://github.com/Amine-LG). Independently curated. |
| Format | Web app: Python backend with a browser 3D viewer; Docker or local Python start |
| Platform and availability | Any modern browser via the hosted site, or self-hosted locally on Windows, macOS or Linux. |
| Jev's role | Jev answers typed questions about the description (kind of creature, body plan, parts, colors, materials and more); code turns the chosen answers into the 3D creature. The app shows each question, options, winner and confidence. |
| Requirements | Nothing for the hosted site. Local forging needs a TypeSafe Jev key; ready-made creatures work without a key. Python 3.11+ or Docker. |
| License | [MIT](https://github.com/Amine-LG/jev-creature-forge/blob/209c586054f20cccc16542af02df15be61f92cba/LICENSE) for the code; some bundled 3D assets carry their own licenses (see NOTICE and ASSETS.md). |

## When to use

- You want to see a sentence turned into a 3D creature through visible typed decisions.
- You want a playful example of Jev choosing options that code then builds.

## How it works

The description is checked by code for named animals, colors, materials and parts, and Jev answers typed questions where code alone cannot decide. Code assembles the creature from the answers, and the viewer lets you turn it, change parts, and make it walk and dance.

## Get started

Open [forge.aminelg.com](https://forge.aminelg.com/), or run locally:

```sh
docker compose up   # then open http://127.0.0.1:8050
```

Forging sends your description to TypeSafe. Not run on the review host.

## Examples and demos

- Hosted app: [forge.aminelg.com](https://forge.aminelg.com/)
- Questions Jev gets: [docs/questions.md](https://github.com/Amine-LG/jev-creature-forge/blob/209c586054f20cccc16542af02df15be61f92cba/docs/questions.md)

## Limits and data handling

Hosted new-creature generation has a daily limit. Descriptions are sent to TypeSafe. Bundled assets have separate licenses.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit 209c586054f20cccc16542af02df15be61f92cba](https://github.com/Amine-LG/jev-creature-forge/tree/209c586054f20cccc16542af02df15be61f92cba0cccc16542af02df15be61f92cba). Inspected the README, LICENSE (MIT), NOTICE, and the TypeSafe client files linked above. The hosted site responded with HTTP 200. Creature generation was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
