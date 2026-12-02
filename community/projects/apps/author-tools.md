# Author Tools by Pawel Debik (Sublime Text plugin for fiction writers: Jev rates senses, show vs tell, mood and tension per paragraph)

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Experimental Sublime Text plugin for novelists writing in Markdown. Jev rates each paragraph for the senses it uses, showing versus telling, "thisness" and tension (0–4), and picks a mood from a list you can replace; the results appear in the status bar and as colour marks drawn over the text, never written into the file. Selecting text sends nothing; scanning sends each paragraph once. The README estimates about $0.20 for a 300-page novel with Jev, and OpenAI's GPT-6 Luna Decisions can be chosen instead.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/pawel-debik/author-tools) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/pawel-debik/author-tools#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (0BSD); BYOK OpenRouter costs, about $0.00006 per paragraph with Jev per the README. Checked 2026-12-03. |
| Jev evidence | [`AuthorTools/ProseAnalysis.py`](https://github.com/pawel-debik/author-tools/blob/9cc4382a741ae03fa4237fc64dbd57e1a54d42ec/AuthorTools/ProseAnalysis.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Pawel Debik (pawel-debik)](https://github.com/pawel-debik). Independently curated. |
| Format | Sublime Text plugin (Python) |
| Platform and availability | Sublime Text plugin (macOS, Windows, Linux). |
| Jev's role | Rates each paragraph (senses, show vs tell, thisness, tension, mood) as typed scores and choices. |
| Requirements | Sublime Text; an OpenRouter API key (one key covers Jev and the alternative model). |
| License | [0BSD](https://github.com/pawel-debik/author-tools/blob/9cc4382a741ae03fa4237fc64dbd57e1a54d42ec/LICENSE) |

## When to use

- Fiction writers who want a quick read on pacing and sensory detail while drafting.
- Mismatch: if you can't send unpublished work to OpenRouter; the README flags provider logging.

## How it works

`AuthorTools/ProseAnalysis.py` posts paragraphs to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with `typesafe/jev-1.13` by default. Integration evidence: [`AuthorTools/ProseAnalysis.py`](https://github.com/pawel-debik/author-tools/blob/9cc4382a741ae03fa4237fc64dbd57e1a54d42ec/AuthorTools/ProseAnalysis.py).

## Get started

Copy the plugin into Sublime's Packages folder and add your OpenRouter key in the settings.

```sh
git clone https://github.com/pawel-debik/author-tools
# copy AuthorTools/ into Sublime Text's Packages folder
# Preferences: Author Tools Settings -> "api_key": "sk-or-..."
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Shortcuts and model choice: [github.com/pawel-debik/author-tools#readme](https://github.com/pawel-debik/author-tools#readme)

## Limits and data handling

Each scanned paragraph goes to OpenRouter and the chosen model provider. Version 0.1, experimental.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 9cc4382a741a](https://github.com/pawel-debik/author-tools/tree/9cc4382a741ae03fa4237fc64dbd57e1a54d42ec). Inspected the README, LICENSE and `AuthorTools/ProseAnalysis.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
