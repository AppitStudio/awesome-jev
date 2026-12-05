# Jev for local Laya by Tyler Mishoulam (an Edge extension and a desktop overlay that colour text on screen by how well it matches what you're looking for)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Two relevance highlighters. The Microsoft Edge extension colours visible passages and product cards green, yellow or red against a search criterion (or by reading quality) using a local Laya model at a loopback address, with no API key. The separate desktop overlay for Windows and macOS uses hosted TypeSafe Jev: it OCRs visible English text under the pointer in any app, sends the passages to `jev-latest` and draws translucent boxes with an adjustable green cutoff.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tbmsindemnify/jev-laya-edge) |
| Maintainer | [Tyler Mishoulam / TBM Public Adjusters](https://github.com/tbmsindemnify). Independently curated. |
| Format | Unpacked Edge extension + Python native helper; Python desktop overlay (Tesseract OCR) |
| Requirements | Edge Stable and Python 3.12 with the Laya server for the extension; for the Jev overlay, Windows or macOS, Tesseract OCR and your own TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`desktop/jev.py`](https://github.com/tbmsindemnify/jev-laya-edge/blob/3ef5f7816c6acb276e2d9b3308c7f91b38ad2a83/desktop/jev.py) at the pinned commit. |

## When to use

- Readers who want to spot the relevant parts of long pages, mail or chat at a glance.
- Mismatch: Linux for the Jev overlay (only the Edge extension supports Linux); only the desktop overlay uses Jev.

## How it works

`desktop/jev.py` posts each OCR batch and your prompt to `https://api.typesafe.ai/v1/systemone` with model `jev-latest` and maps the scores to box colours; the Edge extension's helper (`jev-host.py`) calls the local Laya server's `/v1/systemone` instead. Integration evidence: [`desktop/jev.py`](https://github.com/tbmsindemnify/jev-laya-edge/blob/3ef5f7816c6acb276e2d9b3308c7f91b38ad2a83/desktop/jev.py).

## Get started

Create a Python 3.12 virtual environment in the checkout, install the desktop requirements and Tesseract, save your TypeSafe key, then launch the overlay.

```sh
git clone https://github.com/tbmsindemnify/jev-laya-edge.git && cd jev-laya-edge
python3.12 -m venv .venv
.venv/bin/python -m pip install -r desktop/requirements.txt
# save your key in ~/.config/typesafe/key, then open "desktop/Start Jev.command" (macOS) or "Start Jev.cmd" (Windows)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Desktop overlay source: [github.com/tbmsindemnify/jev-laya-edge/tree/3ef5f7816c6acb276e2d9b3308c7f91b38ad2a83/desktop](https://github.com/tbmsindemnify/jev-laya-edge/tree/3ef5f7816c6acb276e2d9b3308c7f91b38ad2a83/desktop)
- Edge extension source: [github.com/tbmsindemnify/jev-laya-edge/tree/3ef5f7816c6acb276e2d9b3308c7f91b38ad2a83/edge](https://github.com/tbmsindemnify/jev-laya-edge/tree/3ef5f7816c6acb276e2d9b3308c7f91b38ad2a83/edge)

## Limits and data handling

The Jev overlay sends recognized on-screen text, which can include mail and chat, plus your prompt to TypeSafe; screen images stay in memory for local OCR. Use it only on content you may share. The Edge extension stays on your machine. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 3ef5f7816c6a](https://github.com/tbmsindemnify/jev-laya-edge/tree/3ef5f7816c6acb276e2d9b3308c7f91b38ad2a83). Inspected the README, licence status (no licence file) and `desktop/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
