# Shiguang Album (相册拾光)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Local Mac web app that organizes an Apple Photos library or image folder: Jev screens each photo for content, purpose and keep value, a vision model reviews in detail, and natural-language search finds photos.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/clementzhang29/shiguang-album) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/clementzhang29/shiguang-album](https://github.com/clementzhang29/shiguang-album) — source repository; run from source. |
| Pricing and access | Free source build (Apache-2.0). Needs your own Jev key and, for detailed review, an OpenAI-compatible vision API key; those calls may cost money. Checked 2026-12-26. |
| Jev evidence | [studio/llm.py](https://github.com/clementzhang29/shiguang-album/blob/4ed5823bfca1cff36532ad34c8c6207d3f6805b8/studio/llm.py), [studio/organize.py](https://github.com/clementzhang29/shiguang-album/blob/4ed5823bfca1cff36532ad34c8c6207d3f6805b8/studio/organize.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [clementzhang29](https://github.com/clementzhang29). Independently curated. |
| Format | Local web app on macOS: Python server with a browser UI |
| Platform and availability | macOS (Apple Silicon recommended), local web page at `http://127.0.0.1:8766`; Python 3.12. |
| Jev's role | Jev does a structured first screening of each photo (content, purpose, keep value); an OpenAI-compatible vision API adds detailed topics and a second review; local EmbeddingGemma 2 handles classification and semantic search. |
| Requirements | macOS with Apple Photos, Python 3.12, your own Jev API key; optional local EmbeddingGemma 2 weights downloaded separately; Photos permission for the terminal or app that starts the server. |
| License | [Apache-2.0](https://github.com/clementzhang29/shiguang-album/blob/4ed5823bfca1cff36532ad34c8c6207d3f6805b8/LICENSE) |

## When to use

- You want to sort a large Apple Photos library with a fast Jev screening step before a detailed vision-model review.
- You want a local Mac tool that writes photo categories into Apple Photos albums.

## How it works

The local server reads cached photo previews. Jev answers typed screening questions about each photo, a vision model reviews in detail, and low-confidence items stay for manual judgment. Code writes chosen categories into Apple Photos albums; deletion goes through a separate helper with preview and system confirmation.

## Get started

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python studio/server.py   # open http://127.0.0.1:8766
```

Add your Jev and vision API settings in the web page. Photo previews are sent to the configured services only after you allow it. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/clementzhang29/shiguang-album/blob/4ed5823bfca1cff36532ad34c8c6207d3f6805b8/README.md)
- Jev integration: [studio/llm.py](https://github.com/clementzhang29/shiguang-album/blob/4ed5823bfca1cff36532ad34c8c6207d3f6805b8/studio/llm.py)
- Jev integration: [studio/organize.py](https://github.com/clementzhang29/shiguang-album/blob/4ed5823bfca1cff36532ad34c8c6207d3f6805b8/studio/organize.py)

## Limits and data handling

Photo previews are sent to TypeSafe and the configured vision API when cloud judgment is enabled. Local semantic search needs separately downloaded model weights. Intel Macs and other systems are not fully verified. Built on the image-encoding method of Photo Sweep (Apache-2.0; see NOTICE).

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit 4ed5823bfca1](https://github.com/clementzhang29/shiguang-album/tree/4ed5823bfca1cff36532ad34c8c6207d3f6805b8). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
