# Upscore by Mallank Gogri (Hacksgiving personal agent that coaches your credit score; Jev picks each purchase's spending category)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 personal agent on a Fly.io Sprite: forward card alerts and receipts to it or text your spending, and it tracks utilisation, due dates and subscriptions, then gives a dated plan with reminders so you don't pay late or report a high balance. Every number is computed in code; the LLM only reads and writes through tools. Jev assigns each purchase a spending category from a fixed list, which drives the rewards logic.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/MallankG/upscore) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/MallankG/upscore#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on a Fly.io Sprite; you supply Meta model, AgentMail, Slack and (optional) TypeSafe connectors. Checked 2026-11-29. |
| Jev evidence | [`upscore/integrations.py`](https://github.com/MallankG/upscore/blob/0c912666c65a711c9cf53db7ea9545c0240b9bbc/upscore/integrations.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Mallank Gogri](https://github.com/MallankG). Independently curated. |
| Format | Python agent + web dashboard |
| Platform and availability | Web dashboard, Slack/Telegram chat and email, on a Fly.io Sprite. |
| Jev's role | Jev picks a transaction's spending category; code computes utilisation, payoff amounts and dates. |
| Requirements | Python 3, a Fly.io Sprite with connectors (Meta, AgentMail, Slack, optional TypeSafe). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want reminders and a payoff plan from their own card alerts.
- Mismatch: financial advice; it computes from your data only.

## How it works

`upscore/integrations.py` posts a Choice question to `/v1/systemone` through the Sprites TypeSafe connector (`jev-latest`) and keeps the answer only at confidence ≥ 0.5. Integration evidence: [`upscore/integrations.py`](https://github.com/MallankG/upscore/blob/0c912666c65a711c9cf53db7ea9545c0240b9bbc/upscore/integrations.py).

## Get started

Seed a demo database and start the server locally, or deploy to a Sprite.

```sh
git clone https://github.com/MallankG/upscore && cd upscore
UPSCORE_DB=/tmp/demo.db python3 -m upscore.seed
UPSCORE_DB=/tmp/demo.db LLM_API_KEY=... python3 -m upscore.server
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- PRD: [github.com/MallankG/upscore/blob/main/PRD.md](https://github.com/MallankG/upscore/blob/main/PRD.md)

## Limits and data handling

Merchant names go to TypeSafe when Jev is connected; card alerts are processed by the chosen model provider. Hackathon project. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 0c912666c65a](https://github.com/MallankG/upscore/tree/0c912666c65a711c9cf53db7ea9545c0240b9bbc). Inspected the README and `upscore/integrations.py` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
