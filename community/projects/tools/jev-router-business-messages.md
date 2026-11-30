# jev-router by jumakuyevferhat-source (routes incoming business messages with one Jev call: handler, human approval or a large model)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Small Python routing layer for messages that reach a small business (WhatsApp, email, web forms). One Jev call answers four questions together: which intent (Choice), is it urgent (Noul), how much harm a wrong answer would do (Score) and whether the action is hard to undo, such as a refund or cancellation (Noul). Thresholds in `config.yaml` then escalate low-confidence intents to a large model such as Claude, drop spam, send risky or irreversible requests to human approval, and pass the rest to the configured handler. Not the same as the other listed projects named jev-router.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jumakuyevferhat-source/jev-router) |
| Maintainer | [jumakuyevferhat-source](https://github.com/jumakuyevferhat-source). Independently curated. |
| Format | Python library with a YAML config and demo script |
| Requirements | Python with `typesafe-sdk` and a TypeSafe API key; a large-model provider for escalations. |
| License | [MIT](https://github.com/jumakuyevferhat-source/jev-router/blob/b786422c8f8feb88ac37cee24c6035fe6f198a30/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_router/router.py`](https://github.com/jumakuyevferhat-source/jev-router/blob/b786422c8f8feb88ac37cee24c6035fe6f198a30/jev_router/router.py) at the pinned commit. |

## When to use

- Small-business assistants that want most messages handled cheaply and risky ones sent to people.
- Mismatch: a full inbox or helpdesk product.

## How it works

`jev_router/router.py` builds Choice, Noul and Score questions with `typesafe-sdk` and sends them to `jev-latest` in one call, then applies the thresholds from `config.yaml`. Integration evidence: [`jev_router/router.py`](https://github.com/jumakuyevferhat-source/jev-router/blob/b786422c8f8feb88ac37cee24c6035fe6f198a30/jev_router/router.py).

## Get started

Install the requirements, set your key, and run the demo.

```sh
git clone https://github.com/jumakuyevferhat-source/jev-router && cd jev-router
python -m venv .venv && .venv/bin/pip install -r requirements.txt
export TYPESAFE_API_KEY=...
.venv/bin/python demo.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example config: [github.com/jumakuyevferhat-source/jev-router/blob/main/config.yaml](https://github.com/jumakuyevferhat-source/jev-router/blob/main/config.yaml)

## Limits and data handling

Message text is sent to TypeSafe, and escalated messages to the large-model provider.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit b786422c8f8f](https://github.com/jumakuyevferhat-source/jev-router/tree/b786422c8f8feb88ac37cee24c6035fe6f198a30). Inspected the README, LICENSE and `jev_router/router.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
