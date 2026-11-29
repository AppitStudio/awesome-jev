# Jev Evidence Check by mohamedAtoui (frozen experiment on whether Jev 1.13 spots sufficient evidence in MuSiQue question pairs)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Frozen, pre-registered experiment: Jev 1.13 answers one Noul question per case about whether the given paragraphs contain enough evidence to answer a multi-hop question, on 50 matched MuSiQue pairs (100 decisions), compared with the published labels and the dataset authors' saved reference predictions. The sample, prompt, threshold and failure handling are fixed in a written protocol, requests are logged in an append-only ledger with a spending guard, and partial runs withhold full-sample metrics. It generates no answers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/mohamedAtoui/jev-evidence-check) |
| Maintainer | [mohamedAtoui](https://github.com/mohamedAtoui). Independently curated. |
| Format | Python 3.12 CLI (uv) |
| Requirements | Python 3.12, uv, macOS or Linux; a TypeSafe API key for the run step (prepare and report work offline). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_evidence_check/jev.py`](https://github.com/mohamedAtoui/jev-evidence-check/blob/1871ba4cea3ec05ceb16435a0ac73e127e7e9e96/src/jev_evidence_check/jev.py) at the pinned commit. |

## When to use

- Researchers checking a decision model on evidence sufficiency for retrieval pipelines.
- Mismatch: ready-made results; reports are produced locally and not committed.

## How it works

`src/jev_evidence_check/jev.py` posts each case to `https://api.typesafe.ai/v1/systemone` with `jev-1.13.0` and a single Noul question, without retries. Integration evidence: [`src/jev_evidence_check/jev.py`](https://github.com/mohamedAtoui/jev-evidence-check/blob/1871ba4cea3ec05ceb16435a0ac73e127e7e9e96/src/jev_evidence_check/jev.py).

## Get started

Sync dependencies, add your key, then prepare, run and report.

```sh
git clone https://github.com/mohamedAtoui/jev-evidence-check && cd jev-evidence-check
uv sync --locked && cp .env.example .env   # TYPESAFE_API_KEY
uv run jev-evidence --prepare && uv run jev-evidence --run && uv run jev-evidence --report
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Frozen protocol: [github.com/mohamedAtoui/jev-evidence-check/blob/main/docs/protocol.md](https://github.com/mohamedAtoui/jev-evidence-check/blob/main/docs/protocol.md)

## Limits and data handling

The run step makes paid requests ($10 application guard, not a provider cap); reports stay in an ignored local folder. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 1871ba4cea3e](https://github.com/mohamedAtoui/jev-evidence-check/tree/1871ba4cea3ec05ceb16435a0ac73e127e7e9e96). Inspected the README, licence status (no licence file) and `src/jev_evidence_check/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
