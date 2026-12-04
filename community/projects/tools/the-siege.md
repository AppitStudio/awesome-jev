# The Siege by Henni (four model lookouts guard one shop: Jev against language models on live security judgments)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Browser replay in which four castles face the same 200 hand-written web-shop events in five attack waves, and each castle's lookout is a different model (Jev, Gemini Flash, Claude Opus 5.5 and OpenAI's Terra). Each lookout answers four typed questions per visitor (any attack, hostile intent, attack kind, severity), plain code turns the answers into orders, and the page shows what each model answered, how long it took and what it cost. It also includes a question-wording experiment; the README says the set is small and not a benchmark.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Hendrik040/jev-security) |
| Maintainer | [Henni (Hendrik040)](https://github.com/Hendrik040). Independently curated. |
| Format | Python recorder (uv) + static browser page |
| Requirements | uv and Python 3.11; four provider API keys to record a live round (the committed recordings and fixture need none). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`recorder/clients/jev.py`](https://github.com/Hendrik040/jev-security/blob/bb0f40a9423c054eb189c6ba58571bbf8d6bc08c/recorder/clients/jev.py) at the pinned commit. |

## When to use

- Security engineers curious how a decision model compares with LLMs on per-request triage, latency and cost.
- Mismatch: a WAF or a ranking of models; the test set is the authors' own.

## How it works

`recorder/clients/jev.py` uses `TypeSafeClient` from `typesafe_sdk` against `https://api.typesafe.ai` with the pinned model and four typed questions per event from `recorder/questions.py`; recordings are written to `recordings/` and read by `siege/`. Integration evidence: [`recorder/clients/jev.py`](https://github.com/Hendrik040/jev-security/blob/bb0f40a9423c054eb189c6ba58571bbf8d6bc08c/recorder/clients/jev.py).

## Get started

Run the tests and open the page on the fixture round; recording a live round asks for confirmation before any paid request.

```sh
git clone https://github.com/Hendrik040/jev-security && cd jev-security
uv run pytest -q
python serve.py   # then open http://127.0.0.1:8770/siege/?round=fixture
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Recorded rounds: [github.com/Hendrik040/jev-security/tree/main/recordings/live](https://github.com/Hendrik040/jev-security/tree/main/recordings/live)

## Limits and data handling

Live rounds send synthetic events to TypeSafe, Google, Anthropic and OpenAI. All addresses and hosts are documentation ranges. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit bb0f40a9423c](https://github.com/Hendrik040/jev-security/tree/bb0f40a9423c054eb189c6ba58571bbf8d6bc08c). Inspected the README, licence status (no licence file) and `recorder/clients/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
