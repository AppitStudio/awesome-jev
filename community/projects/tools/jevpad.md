# jevpad by Agenteer (a scratchpad for Jev questions, with support-triage and reading-list examples)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Python CLI where you keep the questions you want answered about a piece of text in a YAML file, run them on one message or a CSV, and see exactly what Jev was asked and answered, with probabilities. It ships a playground, an offline fixture mode, two worked applications (support triage and a personalised reading list) and a comparison of Jev with other models, and it records every call so runs can be listed and replayed. It accompanies Agenteer's "Jev AI Full Tutorial".

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/agenteer/jevpad) |
| Maintainer | [Agenteer (agenteer)](https://github.com/agenteer). Independently curated. |
| Format | Python CLI (uv) |
| Requirements | Python and uv; a TypeSafe API key for live runs (fixture mode needs none). |
| License | [MIT](https://github.com/agenteer/jevpad/blob/789417416aa34c53c8c8fff05b2dae768e1fb223/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jevpad/jev.py`](https://github.com/agenteer/jevpad/blob/789417416aa34c53c8c8fff05b2dae768e1fb223/jevpad/jev.py) at the pinned commit. |

## When to use

- Developers learning how question wording changes Jev's answers, or prototyping a triage flow before writing code.
- Mismatch: a production service; it is a scratchpad and tutorial companion.

## How it works

`jevpad/jev.py` calls Jev through TypeSafe's Python SDK with the questions from files such as `recipes/try/questions.yaml`; `recipes/messages/policy.py` and `recipes/reading/policy.py` turn answers into actions. Integration evidence: [`jevpad/jev.py`](https://github.com/agenteer/jevpad/blob/789417416aa34c53c8c8fff05b2dae768e1fb223/jevpad/jev.py).

## Get started

Clone, sync and try the fixture mode, then add a key and ask your own questions.

```sh
git clone https://github.com/agenteer/jevpad && cd jevpad
uv sync
cp .env.example .env   # TYPESAFE_API_KEY
uv run jevpad messages --mode fixture --input data/messages.csv
uv run jevpad try "I paid for the same order twice. Please return only the duplicate payment."
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Tutorial: [agenteer.com/resources/jev-ai-full-tutorial/](https://agenteer.com/resources/jev-ai-full-tutorial/)

## Limits and data handling

Text you run goes to TypeSafe (and to other providers in the comparison). Not a TypeSafe product.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 789417416aa3](https://github.com/agenteer/jevpad/tree/789417416aa34c53c8c8fff05b2dae768e1fb223). Inspected the README, LICENSE and `jevpad/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
