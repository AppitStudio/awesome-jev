# Jev Panel for Hermes by syntaxerror64 (desktop sidebar with switches and local statistics for the hermes-jev-skills plugin)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Hermes desktop plugin that adds a Jev Panel page for the already-listed hermes-jev-skills plugin: switches for routing, skill suggestions, web screening and notices (the same values `/jev` writes), plus local statistics such as decisions per day, routed turns, latency percentiles, flagged web results and recent routing decisions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/syntaxerror64/hermes-jev-panel) |
| Maintainer | [syntaxerror64](https://github.com/syntaxerror64). Independently curated. |
| Format | Hermes desktop plugin (Python FastAPI router + JavaScript UI) |
| Requirements | Hermes desktop with [hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills) installed; Python 3 for `install.py`. |
| License | [MIT](https://github.com/syntaxerror64/hermes-jev-panel/blob/18100f6934add1222583aa2695efb4f6402b5925/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`dashboard/plugin_api.py`](https://github.com/syntaxerror64/hermes-jev-panel/blob/18100f6934add1222583aa2695efb4f6402b5925/dashboard/plugin_api.py) at the pinned commit. |

## When to use

- hermes-jev-skills users who want to see what Jev decided and toggle its features without typing `/jev` commands.
- Mismatch: anyone not running hermes-jev-skills; with no decision log there is nothing to show.

## How it works

`dashboard/plugin_api.py` reads hermes-jev's own decision log (`jev-decisions.jsonl`, decision metadata only) and writes its `jev/state.json` switches; `desktop/plugin.js` renders the page. The panel itself never calls Jev or any network service; the Jev calls are made by hermes-jev-skills. Integration evidence: [`dashboard/plugin_api.py`](https://github.com/syntaxerror64/hermes-jev-panel/blob/18100f6934add1222583aa2695efb4f6402b5925/dashboard/plugin_api.py).

## Get started

Clone and run the installer, then reload desktop plugins in Hermes.

```sh
git clone https://github.com/syntaxerror64/hermes-jev-panel
cd hermes-jev-panel
python3 install.py --check   # dry run
python3 install.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Desktop page: [github.com/syntaxerror64/hermes-jev-panel/blob/18100f6934add1222583aa2695efb4f6402b5925/desktop/plugin.js](https://github.com/syntaxerror64/hermes-jev-panel/blob/18100f6934add1222583aa2695efb4f6402b5925/desktop/plugin.js)
- Parent plugin: [github.com/kerpopule/hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills)

## Limits and data handling

Companion to hermes-jev-skills, not a Jev client itself; it reads local decision metadata and sends nothing anywhere. Created 2026-12-14.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 18100f6934ad](https://github.com/syntaxerror64/hermes-jev-panel/tree/18100f6934add1222583aa2695efb4f6402b5925). Inspected the README, LICENSE status and `dashboard/plugin_api.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
