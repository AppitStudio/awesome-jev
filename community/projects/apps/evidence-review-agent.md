# Evidence Review Agent by zser99 (Korean HR tool checking tuition and medical-expense receipts; Jev rules on each policy condition)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Korean web app for employee tuition and medical-expense support: it extracts fields from uploaded receipts and certificates, compares them with the application, and has Jev decide each policy condition one by one, sorting cases into approve, reject or check-by-staff. Every decision keeps the policy clause, the evidence value and a confidence for audits and appeals; admins can upload policies and run regression tests before they take effect. Vue frontend, Spring Boot backend, FastAPI AI server; UI and docs in Korean.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zser99/evidence-review-agent) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/zser99/evidence-review-agent#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (Docker); demo runs without keys using a stand-in model, Jev needs a TypeSafe or AIML API key. Checked 2026-11-29. |
| Jev evidence | [`ai-server/app/decision/jev.py`](https://github.com/zser99/evidence-review-agent/blob/32c6ebf0cc5c1786ddf9f99ab689a2a8534195d8/ai-server/app/decision/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [zser99](https://github.com/zser99). Independently curated. |
| Format | Vue + Spring Boot + FastAPI (Docker) |
| Platform and availability | Self-hosted web app (Docker Compose; Helm and AWS scripts included). |
| Jev's role | Jev decides each policy condition with a confidence; code sorts the case; staff confirm uncertain ones. |
| Requirements | Docker; optional TypeSafe (`JEV_API_KEY`) and OpenAI keys. Without keys a stand-in model runs the full flow. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- HR teams prototyping auditable benefit-claim checks.
- Mismatch: non-Korean deployments without translating the policies and UI.

## How it works

`ai-server/app/decision/jev.py` posts the extracted evidence and policy conditions to `https://api.typesafe.ai/v1/systemone` (`jev-1.14.0`, or through AIML API) and returns per-condition verdicts with confidence. Integration evidence: [`ai-server/app/decision/jev.py`](https://github.com/zser99/evidence-review-agent/blob/32c6ebf0cc5c1786ddf9f99ab689a2a8534195d8/ai-server/app/decision/jev.py).

## Get started

Copy the env file, add keys if you have them, and start the stack with Docker Compose.

```sh
git clone https://github.com/zser99/evidence-review-agent && cd evidence-review-agent
cp .env.example .env   # optional: JEV_API_KEY, OPENAI_API_KEY
docker compose up -d --build   # http://localhost:8088
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo walkthrough (Korean): [github.com/zser99/evidence-review-agent#readme](https://github.com/zser99/evidence-review-agent#readme)

## Limits and data handling

Uploaded receipts and extracted values are sent to TypeSafe (and OpenAI if set). Demo data is fictional. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 32c6ebf0cc5c](https://github.com/zser99/evidence-review-agent/tree/32c6ebf0cc5c1786ddf9f99ab689a2a8534195d8). Inspected the README, licence status (no licence file) and `ai-server/app/decision/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
