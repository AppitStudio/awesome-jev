# Jevkit by Igor Zimarev (local toolkit for typed questions over PDFs and grading RAG answers against a golden dataset with Jev)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Local Python toolkit, CLI and optional web UI built as a companion to a RAG evaluation project (ELFMo Decision Lab). It asks Jev yes/no, choice, scale and locate questions over local PDFs and folders, with page retrieval, evidence previews and uncertainty flags, and grades a pipeline's answers against a golden dataset: for each answer, the probability that it is truthful and complete, with a pass, review or fail verdict exported to Excel or CSV. A bench mode compares Jev with an LLM on the same pages under a cost cap. All checked-in examples are synthetic. Distinct from the other listed projects named jevkit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zimaBloo/jevkit) |
| Maintainer | [Igor Zimarev (zimaBloo)](https://github.com/zimaBloo). Independently curated. |
| Format | Python package + CLI + local web UI (`pip install -e ".[web]"`) |
| Requirements | Python 3.11+; an OpenRouter key; optional poppler `pdftotext`. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jevkit/config.py`](https://github.com/zimaBloo/jevkit/blob/d4db2d4e8c8b16cc3eb4c7f740d8075fda979417/src/jevkit/config.py) at the pinned commit. |

## When to use

- RAG teams that want per-answer truthful/complete grades against golden references.
- Mismatch: a hosted service; it runs locally on documents you are allowed to send to OpenRouter.

## How it works

`src/jevkit/config.py` pins `typesafe/jev-1.14-20261014` on OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) and refuses to send the key anywhere else unless `JEVKIT_ALLOW_CUSTOM_URL=1` is set. Integration evidence: [`src/jevkit/config.py`](https://github.com/zimaBloo/jevkit/blob/d4db2d4e8c8b16cc3eb4c7f740d8075fda979417/src/jevkit/config.py).

## Get started

Install from a checkout, then use the web UI or grade from the command line.

```sh
git clone https://github.com/zimaBloo/jevkit && cd jevkit
python3 -m venv .venv && .venv/bin/python -m pip install -e ".[web]"
export OPENROUTER_API_KEY=...
.venv/bin/jevkit serve   # http://localhost:8765
.venv/bin/jevkit grade pipeline_outputs.csv --golden golden_dataset.xlsx --out graded.xlsx
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Quick start: [github.com/zimaBloo/jevkit/blob/main/QUICKSTART.md](https://github.com/zimaBloo/jevkit/blob/main/QUICKSTART.md)

## Limits and data handling

Page text and answers go to OpenRouter/TypeSafe. The README publishes no private benchmark numbers and says confidence is not a guarantee of correctness. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit d4db2d4e8c8b](https://github.com/zimaBloo/jevkit/tree/d4db2d4e8c8b16cc3eb4c7f740d8075fda979417). Inspected the README, licence status (no licence file) and `src/jevkit/config.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
