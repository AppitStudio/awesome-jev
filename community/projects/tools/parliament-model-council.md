# Parliament by Vuiora (local multi-model council that can cast every seat's yes/no vote with Jev 1.14)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A local workbench (Chinese UI) where several OpenRouter models each propose a plan or code change, run the same tests in an isolated copy, then vote as a weighted parliament with a veto threshold; you review every vote and diff before anything is written. Seats normally vote with their own model, and an optional native Jev 1.14 mode asks TypeSafe's decision model for each seat's typed yes/no ballot.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Vuiora/Parliament) |
| Maintainer | [Vuiora](https://github.com/Vuiora). Independently curated. |
| Format | Python standard-library server + browser UI |
| Requirements | Python 3.12+; an OpenRouter key for live runs (offline samples need none); Docker for the code-evaluation sandbox. |
| License | [Apache-2.0](https://github.com/Vuiora/Parliament/blob/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`seirei/router.py`](https://github.com/Vuiora/Parliament/blob/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/seirei/router.py) at the pinned commit. |

## When to use

- Getting several models to propose and vote on a change, with a readable record of each ballot and the option to make every ballot a calibrated Jev yes/no.
- Mismatch: unattended automation (writes need your confirmation) or English-only teams (the UI and docs are in Chinese).

## How it works

`seirei/router.py` sends each seat's ballot to OpenRouter's Decisions endpoint with `typesafe/jev-1.14` and one `choice` question (yes/no) when native Jev mode is chosen, and rejects anything that is not a valid typed vote; `seirei/jev.py` counts the valid seats against the veto threshold and runs the debate and re-vote rounds. Without Jev mode, seats vote through ordinary chat calls. Integration evidence: [`seirei/router.py`](https://github.com/Vuiora/Parliament/blob/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/seirei/router.py).

## Get started

Clone and start the local server; the 90-seat sample vote and the offline code evaluation run without an API key.

```sh
git clone https://github.com/Vuiora/Parliament.git && cd Parliament
python -m parliament   # http://127.0.0.1:8765
# optional sandbox image for code evaluation:
docker pull python:3.13-alpine
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Usage guide (Chinese): [github.com/Vuiora/Parliament/blob/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/docs/guide.md](https://github.com/Vuiora/Parliament/blob/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/docs/guide.md)
- Jev vote counting and debate: [github.com/Vuiora/Parliament/blob/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/seirei/jev.py](https://github.com/Vuiora/Parliament/blob/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/seirei/jev.py)
- Screenshots: [github.com/Vuiora/Parliament/tree/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/docs/screenshots](https://github.com/Vuiora/Parliament/tree/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551/docs/screenshots)

## Limits and data handling

Jev is optional: the default is each seat's own model. Live runs send the task, constitution and candidate material to OpenRouter (and TypeSafe in Jev mode) and are billed to your key; re-votes, debates and execution add calls. Code changes run in a Docker sandbox on a copy of the project and are written back only after you confirm.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 441eb5f718c6](https://github.com/Vuiora/Parliament/tree/441eb5f718c6c4de71767c9d464a38027e2dbea9571bd3196e24baf3460b5551). Inspected the README, LICENSE and `seirei/router.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
