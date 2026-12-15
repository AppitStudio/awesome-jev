# Jev Grid Choice by Jev Engineering (find a logo or object in an image: one 49-way Jev Choice over a labelled grid, then a Jev Box on the best cells)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A small Python library and CLI for visual search. It draws a labelled 6×8 grid over the image, asks Jev one Choice question about which cell holds the target (or none), merges neighbouring hot cells into crops, and asks Jev for a Box on each crop. It was built for the hidden-TypeSafe-logo challenge on X and ships 8 synthetic test scenes with recorded answers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Jev-Engineering/jev-grid-choice) |
| Maintainer | [Jev Engineering](https://github.com/Jev-Engineering). Independently curated. |
| Format | Python package and CLI with a demo notebook |
| Requirements | Python with uv (or pip). `TYPESAFE_API_KEY` only for live runs; recorded replay mode needs no key. |
| License | [MIT](https://github.com/Jev-Engineering/jev-grid-choice/blob/659b778ee95b8f5ccae58649c1f5e2e515d532e9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_grid_choice/client.py`](https://github.com/Jev-Engineering/jev-grid-choice/blob/659b778ee95b8f5ccae58649c1f5e2e515d532e9/src/jev_grid_choice/client.py) at the pinned commit. |

## When to use

- You need to find a small logo, icon or object in a large image and want a cheap, explainable search pattern (grid heatmap, then a tight box) to adapt.
- Mismatch: a trained detector or general benchmark; the reported numbers come from 8 synthetic scenes made by the author.

## How it works

`client.py` wraps the TypeSafe SDK and can replay recorded answers from a cache, call the live System One API, or do both (`auto`). `GridChoiceFinder` asks one Choice over cells `A1..F8 + NONE` with a companion Noul for "is the target present", then a Box plus Noul on each merged crop, and fuses overlapping boxes. Integration evidence: [`src/jev_grid_choice/client.py`](https://github.com/Jev-Engineering/jev-grid-choice/blob/659b778ee95b8f5ccae58649c1f5e2e515d532e9/src/jev_grid_choice/client.py).

## Get started

Install in a virtual environment and run the tests and CLI on a bundled scene in replay mode first.

```sh
git clone https://github.com/Jev-Engineering/jev-grid-choice.git
cd jev-grid-choice
uv venv && uv pip install -e ".[dev]"
.venv/bin/pytest
jev-grid-choice data/scenes/05_geometric_distractors.png --out detected.png
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo notebook (replays recorded answers): [github.com/Jev-Engineering/jev-grid-choice/blob/659b778ee95b8f5ccae58649c1f5e2e515d532e9/notebooks/jev_grid_choice_demo.ipynb](https://github.com/Jev-Engineering/jev-grid-choice/blob/659b778ee95b8f5ccae58649c1f5e2e515d532e9/notebooks/jev_grid_choice_demo.ipynb)
- Original challenge post: [x.com/prodnotgod/status/2132626327610278035](https://x.com/prodnotgod/status/2132626327610278035)

## Limits and data handling

The headline scores ("#1 of 10" methods, macro F1 0.917, about $0.0004 per image) are the author's, measured on 8 synthetic scenes; they were not re-run for this listing. Live runs send images to TypeSafe. The README notes the recorded runs used TypeSafe's image access header.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit 659b778ee95b](https://github.com/Jev-Engineering/jev-grid-choice/tree/659b778ee95b8f5ccae58649c1f5e2e515d532e9). Inspected the README, LICENSE status and `src/jev_grid_choice/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
