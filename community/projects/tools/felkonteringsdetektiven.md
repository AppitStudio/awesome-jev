# Felkonteringsdetektiven (Swedish hackathon demo where Jev flags likely miscoded supplier invoices in municipal open data)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A two-hour Gille xmas hack 2026 demo on Södertälje municipality's open supplier-payment data (about 630,000 invoice lines): the top 1,000 supplier × account × department combinations are put to Jev as a plausibility yes/no and a 1–5 miscoding score, and a GitHub Pages report lists the most likely miscodings and the cases Jev is least sure about for a person to check. Swedish UI and docs.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mynsta123/felkonteringsdetektiven) |
| Maintainer | [mynsta123](https://github.com/mynsta123). Independently curated. |
| Format | Python scripts + static HTML report |
| Requirements | Python 3 with `requests`; the municipality's raw CSV files (not committed); an OpenRouter key for live calls, or `--mock` for fake answers. Cached Jev answers ship in the repo. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_client.py`](https://github.com/mynsta123/felkonteringsdetektiven/blob/e3ff10c307b1344814a0f881d6e83c64346b736c/src/jev_client.py) at the pinned commit. |

## When to use

- Showing how a calibrated yes/no plus a score can triage a large ledger and hand the unsure cases to a person.
- Mismatch: audit conclusions. A flag is Jev's plausibility judgement on public data, not a finding that an invoice was miscoded.

## How it works

`src/aggregera.py` de-duplicates and aggregates invoice lines; `src/analysera.py` asks two questions per combination through `src/jev_client.py`, which posts to OpenRouter's Decisions endpoint (`typesafe/jev-1.14` by default) and caches every answer with its confidence in `cache/jev_svar.jsonl`; `src/rapport.py` builds the report. An optional `src/berika.py` step uses a chat model with web search (via OpenRouter) to describe what each supplier does. Integration evidence: [`src/jev_client.py`](https://github.com/mynsta123/felkonteringsdetektiven/blob/e3ff10c307b1344814a0f881d6e83c64346b736c/src/jev_client.py).

## Get started

Install the requirements, aggregate the raw CSVs, then run the analysis (live or `--mock`) and build the report.

```sh
git clone https://github.com/mynsta123/felkonteringsdetektiven.git && cd felkonteringsdetektiven
pip install -r requirements.txt
python src/aggregera.py
python src/analysera.py --mock   # or --antal 50 with OPENROUTER_API_KEY in .env
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hosted report: [mynsta123.github.io/felkonteringsdetektiven/](https://mynsta123.github.io/felkonteringsdetektiven/)
- Five-minute demo script (Swedish): [github.com/mynsta123/felkonteringsdetektiven/blob/e3ff10c307b1344814a0f881d6e83c64346b736c/DEMO.md](https://github.com/mynsta123/felkonteringsdetektiven/blob/e3ff10c307b1344814a0f881d6e83c64346b736c/DEMO.md)
- Cached Jev answers: [github.com/mynsta123/felkonteringsdetektiven/blob/e3ff10c307b1344814a0f881d6e83c64346b736c/cache/jev_svar.jsonl](https://github.com/mynsta123/felkonteringsdetektiven/blob/e3ff10c307b1344814a0f881d6e83c64346b736c/cache/jev_svar.jsonl)

## Limits and data handling

No licence file on the reviewed commit. The report names real suppliers from public municipal data; flags are model judgements for human review, not findings. Combinations (supplier, account, department, amounts) go to OpenRouter and TypeSafe; the optional enrichment step sends supplier names to a chat model with web search. Hackathon prototype.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit e3ff10c307b1](https://github.com/mynsta123/felkonteringsdetektiven/tree/e3ff10c307b1344814a0f881d6e83c64346b736c). Inspected the README, the repository root (no licence file) and `src/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
