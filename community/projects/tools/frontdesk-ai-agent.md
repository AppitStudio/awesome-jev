# Frontdesk AI Agent by Pong (a self-hosted clinic front desk where Jev triages every message and fact-checks answers before they are sent)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

An open-source, self-hosted front desk for a single business, demoed as a fictional Singapore health-screening centre. Customers chat in an embeddable widget that answers from the knowledge base with sources and books, reschedules or cancels appointments; staff get an admin console with take-over, catalogue, schedules, budgets and token/cost tracking. Jev answers six typed triage questions per message (intent, language, medical advice, emergency, prompt injection, frustration) so medical, emergency and injection messages get fixed replies without reaching the LLM, and checks that every knowledge answer is supported by its cited passages before it is sent. Five languages.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/pingpongtable/frontdesk-ai-agent) |
| Maintainer | [Pong (pingpongtable)](https://github.com/pingpongtable). Independently curated. |
| Format | Python (FastAPI, Pydantic AI) API + React admin and widget; Docker Compose |
| Requirements | uv, Node 20+, pnpm and Docker (Postgres with pgvector, Redis); an OpenRouter key for live mode (`TRIAGE_MODEL=typesafe/jev-1.13`). `MODEL_MODE=offline` needs no key. |
| License | [MIT](https://github.com/pingpongtable/frontdesk-ai-agent/blob/f1b701695780f068c85c233d030e32e0c58824ad/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`apps/api/app/agent/classifier.py`](https://github.com/pingpongtable/frontdesk-ai-agent/blob/f1b701695780f068c85c233d030e32e0c58824ad/apps/api/app/agent/classifier.py) at the pinned commit. |

## When to use

- Clinics or service businesses prototyping a chat front desk that must refuse medical advice and hand off when unsure.
- Mismatch: a turnkey hosted product; it is a demo configured for a fictional hospital and needs your own data, hosting and compliance review.

## How it works

`apps/api/app/agent/classifier.py` (`JevClassifier`) posts the recent conversation as `state` with typed questions to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`, model `typesafe/jev-1.13`); if Jev fails, a small LLM answers the same schema and keyword rules are the last fallback. A second Jev call judges whether a drafted answer is supported by its sources against an admin-set threshold. Integration evidence: [`apps/api/app/agent/classifier.py`](https://github.com/pingpongtable/frontdesk-ai-agent/blob/f1b701695780f068c85c233d030e32e0c58824ad/apps/api/app/agent/classifier.py).

## Get started

Copy the env file, install, start Postgres and Redis, migrate, run the three apps and seed the demo data.

```sh
git clone https://github.com/pingpongtable/frontdesk-ai-agent && cd frontdesk-ai-agent
cp .env.example .env   # set JWT_SECRET; MODEL_MODE=offline needs no API key
make install && make up && make migrate
make dev-api   # then make dev-admin, make dev-widget, make seed
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (architecture, screenshots, quick start): [github.com/pingpongtable/frontdesk-ai-agent/blob/f1b701695780f068c85c233d030e32e0c58824ad/README.md](https://github.com/pingpongtable/frontdesk-ai-agent/blob/f1b701695780f068c85c233d030e32e0c58824ad/README.md)
- Technical walkthrough with the Jev request format: [github.com/pingpongtable/frontdesk-ai-agent/blob/f1b701695780f068c85c233d030e32e0c58824ad/docs/TECHNICAL.md](https://github.com/pingpongtable/frontdesk-ai-agent/blob/f1b701695780f068c85c233d030e32e0c58824ad/docs/TECHNICAL.md)

## Limits and data handling

Demo data only (fictional hospital, doctors and prices); it does not give medical advice. Live mode sends customer messages to OpenRouter (Jev and the reply LLMs); ID numbers are masked first. Default Jev model is 1.13. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit f1b701695780](https://github.com/pingpongtable/frontdesk-ai-agent/tree/f1b701695780f068c85c233d030e32e0c58824ad). Inspected the README, LICENSE and `apps/api/app/agent/classifier.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
