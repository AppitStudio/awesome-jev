# meta-slide by Seungho (Claude Code plugin that builds Korean slide decks; Jev picks the template, infographic, colours and font)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code plugin that makes presentations following a company's strategic-presentation principles: write an outline and Jev chooses a template, whether to use an infographic and which one, a colour system and a Korean typeface, then the deck is built, captured slide by slide and checked automatically. A local gallery shows the 230 bundled templates, infographics, colours and fonts.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hjsh200219/meta-slide) |
| Maintainer | [Seungho (hjsh200219)](https://github.com/hjsh200219). Independently curated. |
| Format | Claude Code plugin (Python, standard library) |
| Requirements | Claude Code; Python 3.9+; a TypeSafe API key (or `--no-jev` for defaults); Playwright with Chromium and Pillow for captures and checks. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`skills/meta-slide/jev.py`](https://github.com/hjsh200219/meta-slide/blob/eca76d7d5d8551698929f11daacae1d774a3f75c/skills/meta-slide/jev.py) at the pinned commit. |

## When to use

- Korean-speaking teams who want consistent decks from an outline inside Claude Code.
- Mismatch: English decks or other style guides without adapting the principles.

## How it works

`skills/meta-slide/jev.py` posts the outline and choice questions to `https://api.typesafe.ai/v1/systemone` (model `jev-latest`), reading the key saved by `setup.py`; `slide.py` uses the answers to build the deck. Integration evidence: [`skills/meta-slide/jev.py`](https://github.com/hjsh200219/meta-slide/blob/eca76d7d5d8551698929f11daacae1d774a3f75c/skills/meta-slide/jev.py).

## Get started

Add the marketplace, install the plugin, save your Jev key once and open the gallery.

```sh
claude plugin marketplace add hjsh200219/meta-slide
claude plugin install meta-slide@meta-slide
python3 skills/meta-slide/slide.py   # local gallery
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Sources and licences: [github.com/hjsh200219/meta-slide#출처라이선스](https://github.com/hjsh200219/meta-slide#출처라이선스)

## Limits and data handling

Outline text (up to about 6,000 characters) goes to TypeSafe and also to Claude. Bundled templates and assets are MIT or SIL OFL as listed in the README; the plugin's own code has no licence file. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit eca76d7d5d85](https://github.com/hjsh200219/meta-slide/tree/eca76d7d5d8551698929f11daacae1d774a3f75c). Inspected the README, licence status (no licence file) and `skills/meta-slide/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
