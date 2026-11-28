# lucix by Carlos Antelo (cuts long documents down to the sections a task needs before they reach an LLM; Jev judges each section)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Command-line tool and Python package that takes a file, folder or web page plus a task description, asks Jev one question per section (does it state information the task needs?), and keeps only the useful sections, reporting how sure it is that nothing needed was dropped and letting you read back what it removed. The author's report (REPORT.md) on Wikipedia articles, papers and software docs claims 59–83% of text removed with 91–99% of task-relevant content kept. Answers are cached on disk so reruns are free.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anteloc/lucix) |
| Maintainer | [Carlos Antelo](https://github.com/anteloc). Independently curated. |
| Format | Python CLI and library (also a local server) |
| Requirements | Python 3.13+ and a TypeSafe API key. |
| License | [AGPL-3.0](https://github.com/anteloc/lucix/blob/c9d0f854183c5e02e4edf98524595b9a90b9295c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/lucix/jev.py`](https://github.com/anteloc/lucix/blob/c9d0f854183c5e02e4edf98524595b9a90b9295c/src/lucix/jev.py) at the pinned commit. |

## When to use

- Developers feeding long documents to agents who want fewer tokens without an embedding index.
- Mismatch: tasks where every detail matters; dropped sections are judged by a model and can be wrong.

## How it works

`src/lucix/jev.py` sends each chunk to TypeSafe's System One endpoint (`https://api.typesafe.ai/v1/systemone`) as Noul/Score questions, caches the answers in a local SQLite store, and turns the probabilities into signal-to-noise metrics used to select sections. Integration evidence: [`src/lucix/jev.py`](https://github.com/anteloc/lucix/blob/c9d0f854183c5e02e4edf98524595b9a90b9295c/src/lucix/jev.py).

## Get started

Install with uv or pipx from GitHub, set your TypeSafe key, and point it at a page with a task.

```sh
uv tool install git+https://github.com/anteloc/lucix
export TYPESAFE_API_KEY=your-key
lucix denoise https://en.wikipedia.org/wiki/Espresso --task "How is espresso brewed?"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Evaluation report: [github.com/anteloc/lucix/blob/main/REPORT.md](https://github.com/anteloc/lucix/blob/main/REPORT.md)

## Limits and data handling

Each section is sent to TypeSafe. Reduction and recall figures are the author's own experiments. Code is AGPL-3.0; documentation and research material are CC BY-SA 4.0.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit c9d0f854183c](https://github.com/anteloc/lucix/tree/c9d0f854183c5e02e4edf98524595b9a90b9295c). Inspected the README, LICENSE, `CC-BY-SA-4.0`, REPORT.md and `src/lucix/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
