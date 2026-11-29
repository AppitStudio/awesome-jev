# readiness-agent by Tae-Hyun Lee (Korean reference RAG agent for loan-review readiness checks; Jev judges before and after the LLM, with an eval harness)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Korean-language reference project: a DeepAgents RAG agent that tells a sales rep whether a (fictional) loan case's documents are ready for review and drafts an answer with citations. Jev makes four judgments around the open-weight LLMs (Qwen, Gemma via OpenRouter): intent, which files matter, which sentences to keep, and whether each claim is supported, plus Jev-as-judge in the evaluation harness. Guardrails cover kill switch, pseudonymisation, endpoint allow-list, human approval for writes and budgets; everything also runs offline with recorded Jev answers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/theco2de/readiness-agent) |
| Maintainer | [Tae-Hyun Lee](https://github.com/theco2de). Independently curated. |
| Format | Python agent + evaluation harness (docs in Korean) |
| Requirements | Python 3.15 and uv; an OpenRouter key (LLM and Jev) or a TypeSafe key for live runs; none for offline mode. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`app/jev/client.py`](https://github.com/theco2de/readiness-agent/blob/9645d33b2e3402ff6d17ce78b51809fd9096d6b6/app/jev/client.py) at the pinned commit. |

## When to use

- Developers studying where to put a decision model around a regulated RAG agent.
- Mismatch: production lending; the customer and data are fictional.

## How it works

`app/jev/client.py` calls Jev either directly at `https://api.typesafe.ai` (`TYPESAFE_API_KEY`) or through OpenRouter (`typesafe/jev-1.14`), with record and replay for offline runs. Integration evidence: [`app/jev/client.py`](https://github.com/theco2de/readiness-agent/blob/9645d33b2e3402ff6d17ce78b51809fd9096d6b6/app/jev/client.py).

## Get started

Install with uv, copy the env file and run the doctor command; offline mode needs no keys.

```sh
git clone https://github.com/theco2de/readiness-agent && cd readiness-agent
uv python install 3.15 && uv sync
cp .env.example .env
uv run readiness doctor
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Step guides: [github.com/theco2de/readiness-agent/tree/main/docs](https://github.com/theco2de/readiness-agent/tree/main/docs)

## Limits and data handling

Live mode sends pseudonymised case text to OpenRouter/TypeSafe. Documentation is in Korean. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 9645d33b2e34](https://github.com/theco2de/readiness-agent/tree/9645d33b2e3402ff6d17ce78b51809fd9096d6b6). Inspected the README, `app/config.py` and `app/jev/client.py` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
