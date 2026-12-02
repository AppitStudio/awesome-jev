# Jevlab by Manuel J. Sánchez-Franco (Spanish-language teaching lab for text classification with Jev and entity extraction with GLiNER2)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Local browser app for students and researchers to practise classifying texts, compare results and understand confidence calculations. Classification runs on Jev with your own TypeSafe key (or a clearly labelled simulation), entity extraction on a local GLiNER2 install (or a lexical simulation), and a formula lab explains the maths. A small local Python server proxies requests so the key never reaches the browser, and the app ships an academic-integrity notice about human verification and data protection. Interface and docs are in Spanish.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/majesus/Jevlab) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/majesus/Jevlab#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); BYOK TypeSafe costs for real classification; the simulation mode needs no key. Checked 2026-12-03. |
| Jev evidence | [`jev_server.py`](https://github.com/majesus/Jevlab/blob/d4866bc79ec743a3fa7dc80acf233012da63634e/jev_server.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Manuel J. Sánchez-Franco (majesus)](https://github.com/majesus). Independently curated. |
| Format | Local web app (HTML/JS + Python proxy) |
| Platform and availability | Local web app in the browser (Windows, macOS or Linux launcher scripts). |
| Jev's role | Classifies the texts you define against your categories, with probabilities shown for teaching. |
| Requirements | Python 3; a TypeSafe API key for real Jev classification; optional local GLiNER2 install for entity extraction. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Teachers and researchers in Spanish-speaking programmes introducing text classification and calibrated confidence.
- Mismatch: production annotation pipelines; this is a teaching tool.

## How it works

`jev_server.py` proxies `POST /api/systemone` to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`, validated model IDs) so the key stays on the local server. Integration evidence: [`jev_server.py`](https://github.com/majesus/Jevlab/blob/d4866bc79ec743a3fa7dc80acf233012da63634e/jev_server.py).

## Get started

Download the ZIP, extract it and start the launcher for your OS.

```sh
git clone https://github.com/majesus/Jevlab && cd Jevlab
sh iniciar.sh          # Windows: INICIAR.bat
# add your TypeSafe key in the app for real Jev classification
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Academic integrity notice: [github.com/majesus/Jevlab/blob/main/INTEGRIDAD_ACADEMICA.md](https://github.com/majesus/Jevlab/blob/main/INTEGRIDAD_ACADEMICA.md)

## Limits and data handling

In real Jev mode your texts go to TypeSafe; the README asks you to check licences and personal-data permissions first. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit d4866bc79ec7](https://github.com/majesus/Jevlab/tree/d4866bc79ec743a3fa7dc80acf233012da63634e). Inspected the README, licence status (no licence file) and `jev_server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
