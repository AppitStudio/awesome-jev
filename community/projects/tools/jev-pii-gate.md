# Jev PII gate by Zach Walters (demo that checks every chat reply with Jev so an assistant can't assemble a student's PII)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A small web demo in which every reply from a (scripted, fake) chat LLM passes through Jev before the user sees it. Jev rates which kinds of student detail each reply contains, and code-side combination rules block the reply that would complete a leak such as name + school login + home phone, even when each piece came from a different reply. Includes slow-leak scenarios, a sandbox, offline tests and a repeatable eval. No licence file.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zachary-walters/jev-demo-pii-gate) |
| Maintainer | [Zach Walters (zachary-walters)](https://github.com/zachary-walters). Independently curated. |
| Format | Python web demo (uvicorn app, just recipes) |
| Requirements | uv, just and a Vercel AI Gateway API key with billing (Jev is called through the gateway as `typesafe-ai/jev`). Tests run offline with a fake Jev. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/jev.py) at the pinned commit. |

## When to use

- Teams exploring output-side PII guards for chat assistants where the leak is a combination of fields across turns, not one field.
- Mismatch: production compliance; this is a demo with a scripted LLM and example policy.

## How it works

`jev.py` is a minimal async client for Jev's System One endpoint on Vercel AI Gateway; `gate.py` asks Jev about each reply's student details, and `policy.py` applies the combination rules and fails closed when Jev can't be reached. The README estimates about $0.00013 per checked reply. Integration evidence: [`jev.py`](https://github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/jev.py).

## Get started

Clone, add your gateway key, start the server and play the scenarios.

```sh
git clone https://github.com/zachary-walters/jev-demo-pii-gate.git && cd jev-demo-pii-gate
cp .env.example .env   # VERCEL_AI_GATEWAY_API_KEY=...
just up                # http://localhost:8795
just test              # offline, fake Jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev client: [github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/jev.py](https://github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/jev.py)
- Gate: [github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/gate.py](https://github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/gate.py)
- Scenarios: [github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/data/scenarios.json](https://github.com/zachary-walters/jev-demo-pii-gate/blob/00edf70f52efa08ec294e59922486f560a2a7ecb/data/scenarios.json)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default; reuse terms unclear). Every assistant reply is sent to Jev through Vercel AI Gateway. The LLM is scripted, so only the gate is real; verdicts are model judgements. Created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 00edf70f52ef](https://github.com/zachary-walters/jev-demo-pii-gate/tree/00edf70f52efa08ec294e59922486f560a2a7ecb). Inspected the README, the repository root (no licence file) and `jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
