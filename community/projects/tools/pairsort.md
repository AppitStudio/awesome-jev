# pairsort by Eric Florenzano (rank anything by asking Jev many small "which of these two is better?" questions and combining them into one calibrated ranking)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Python library and CLI (on PyPI, 1.1.0) that sorts a list by pairwise judgements: it schedules many small A-versus-B questions, sends them to a judge in batches and fits one ranking with probabilities (Bradley–Terry style), with several named questions blended into one order. Jev via OpenRouter is the default judge; TypeSafe-hosted Jev, any `/v1/systemone` server and other providers can be used instead. It also has a `serve` mode exposing `/v1/systemone`, `/v1/decisions` and `/v1/sort`, an MCP server and an evaluation toolkit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ericflo/pairsort) |
| Maintainer | [Eric Florenzano](https://github.com/ericflo). Independently curated. |
| Format | Python library + CLI (`pip install pairsort` / `uvx pairsort`) + optional server and MCP |
| Requirements | Python 3; an OpenRouter API key for the default Jev judge, or a TypeSafe API key, or another supported provider key. |
| License | [MIT](https://github.com/ericflo/pairsort/blob/5a2628dbe5c2267169bab976bd9aadaedeb98454/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`pairsort/backends/jev.py`](https://github.com/ericflo/pairsort/blob/5a2628dbe5c2267169bab976bd9aadaedeb98454/pairsort/backends/jev.py) at the pinned commit. |

## When to use

- Anyone ranking ideas, candidates, drafts or search results where pairwise comparisons are easier than absolute scores.
- Mismatch: ranking a handful of items once; a single list prompt may be enough.

## How it works

`pairsort/backends/jev.py` sends grouped pairwise choice questions over the System One wire format, to TypeSafe or any compatible server; `pairsort/backends/openrouter.py` is the default route to `typesafe/jev` on OpenRouter, and `pairsort/sorter.py` couples the answers into one ranking. Integration evidence: [`pairsort/backends/jev.py`](https://github.com/ericflo/pairsort/blob/5a2628dbe5c2267169bab976bd9aadaedeb98454/pairsort/backends/jev.py).

## Get started

Install from PyPI, set a key and sort a text file from the CLI.

```sh
pip install pairsort
export OPENROUTER_API_KEY=...   # Jev is the default judge
pairsort sort ideas.txt "Which is most useful?"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Docs site: [ericflo.github.io/pairsort/](https://ericflo.github.io/pairsort/)
- PyPI: [pypi.org/project/pairsort/](https://pypi.org/project/pairsort/)

## Limits and data handling

Items and questions go to OpenRouter and TypeSafe (or the backend you pick) with your key; the number of calls grows with the list size. Demo numbers on the docs site are the maintainer's runs.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 5a2628dbe5c2](https://github.com/ericflo/pairsort/tree/5a2628dbe5c2267169bab976bd9aadaedeb98454). Inspected the README, LICENSE and `pairsort/backends/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
