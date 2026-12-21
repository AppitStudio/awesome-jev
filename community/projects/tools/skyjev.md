# SkyJev

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Research testbed that turns browser snapshots into executable choices and compares decision models, including Jev, on synthetic web tasks in an isolated headless Chromium.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ababdotai/skyjev) |
| Maintainer | [ababdotai](https://github.com/ababdotai). Independently curated. |
| Format | Python research testbed and CLI (MIT) |
| Requirements | Python 3.12 or 3.13, uv, Chromium via Playwright; `JEV_API_KEY` only for live Jev runs. |
| License | [MIT](https://github.com/ababdotai/skyjev/blob/b52a4476a72b4a1e8715317166f483cbb15fcfdd/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/skyjev/providers.py`](https://github.com/ababdotai/skyjev/blob/b52a4476a72b4a1e8715317166f483cbb15fcfdd/src/skyjev/providers.py) at the pinned commit. |

## When to use

- You want a replayable harness for testing whether a small decision model can pick the next browser action.
- You want a no-key reference demo you can inspect before spending on any model.

## How it works

Software derives candidate actions from each snapshot; a backend chooses one. The `jev` backend uses `https://api.typesafe.ai/v1/systemone` with `jev-1.16.0` and `JEV_API_KEY` (`providers.py`, `docs/backends.md`). The reference policy runs without any key. Integration evidence: [`src/skyjev/providers.py`](https://github.com/ababdotai/skyjev/blob/b52a4476a72b4a1e8715317166f483cbb15fcfdd/src/skyjev/providers.py).

## Get started

Install with uv, install Chromium for Playwright, and run the reference demo; add a Jev key only for live runs.

```sh
git clone https://github.com/ababdotai/SkyJev.git
cd SkyJev
uv sync --locked --python 3.13
uv run --no-sync playwright install --only-shell chromium
uv run --no-sync skyjev run --engine reference --task tickets-06-1 --output runs/demo
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/ababdotai/skyjev/blob/b52a4476a72b4a1e8715317166f483cbb15fcfdd/src/skyjev/providers.py](https://github.com/ababdotai/skyjev/blob/b52a4476a72b4a1e8715317166f483cbb15fcfdd/src/skyjev/providers.py)
- Project README: [github.com/ababdotai/skyjev/blob/b52a4476a72b4a1e8715317166f483cbb15fcfdd/README.md](https://github.com/ababdotai/skyjev/blob/b52a4476a72b4a1e8715317166f483cbb15fcfdd/README.md)

## Limits and data handling

The author calls it an independent research project on synthetic apps, not a general browser agent. Live Jev runs send page snapshots to TypeSafe and are billed.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit b52a4476a72b](https://github.com/ababdotai/skyjev/tree/b52a4476a72b4a1e8715317166f483cbb15fcfdd). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
