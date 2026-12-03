# AssetCurators OS by Hafid Baslam (self-hosted domain-portfolio CRM; Jev recommends renew, review or drop and buy, watch or skip)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted CRM for domain investors, built in Python/Flask on SQLite: it syncs six registrars and six marketplaces into one console, runs sales landers and a storefront, and includes an AI agent with 91 tools behind explicit confirmation cards for risky actions. Jev handles the portfolio judgments: renew, review or drop for owned domains and buy now, watchlist or skip for acquisitions, with confidence, saved to the database for the agent to apply. Free for personal, noncommercial use; commercial use needs a separate licence.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/peacehritik/assetcurators-os) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/peacehritik/assetcurators-os#readme) (source-built; no separate product site verified). |
| Pricing and access | Source available under PolyForm Noncommercial 1.0.0 (personal and noncommercial use free; commercial licence from the author). BYOK TypeSafe and Gemini costs. Checked 2026-12-03. |
| Jev evidence | [`connectors/typesafe.py`](https://github.com/peacehritik/assetcurators-os/blob/4ca9c4f442b1a0800f62773074a5d9dd02e6e073/connectors/typesafe.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/hafid_bas/status/2128478073423089704)). |
| Maintainer | [Hafid Baslam](https://x.com/hafid_bas) (AssetCurators), repo [peacehritik/assetcurators-os](https://github.com/peacehritik/assetcurators-os). Independently curated. |
| Format | Python/Flask web app + AI agent |
| Platform and availability | Self-hosted web app (Docker Compose demo, or Windows install scripts). |
| Jev's role | Scores each domain for renewal or acquisition and stores the decision and confidence; the agent proposes applying it. |
| Requirements | Python or Docker; registrar and marketplace API credentials for real use; a TypeSafe key for Jev; a Gemini key for the agent. |
| License | [PolyForm Noncommercial 1.0.0](https://github.com/peacehritik/assetcurators-os/blob/4ca9c4f442b1a0800f62773074a5d9dd02e6e073/LICENSE) |

## When to use

- Domain investors who want renewal and buying calls with a confidence they can review before acting.
- Mismatch: commercial or agency use without buying a licence.

## How it works

`connectors/typesafe.py` builds domain metrics and posts Choice/Score/Noul questions to `https://api.typesafe.ai/v1/systemone`; `services/assistant.py` exposes `evaluate_domain_decision` (read) and `apply_typesafe_decision` (write, with confirmation) to the agent. Integration evidence: [`connectors/typesafe.py`](https://github.com/peacehritik/assetcurators-os/blob/4ca9c4f442b1a0800f62773074a5d9dd02e6e073/connectors/typesafe.py).

## Get started

Seed the anonymised demo database and start it with Docker Compose.

```sh
git clone https://github.com/peacehritik/assetcurators-os && cd assetcurators-os
python -X utf8 scripts/seed_demo.py
docker compose up -d --build
# dashboard: http://localhost:3000 (demo login in the README)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Docker Compose demo: [github.com/peacehritik/assetcurators-os#a-60-second-demo-with-docker-compose](https://github.com/peacehritik/assetcurators-os#a-60-second-demo-with-docker-compose)

## Limits and data handling

Domain names and the metrics built from them go to TypeSafe; agent conversations go to Google Gemini. Not OSI open source: PolyForm Noncommercial forbids commercial use.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 4ca9c4f442b1](https://github.com/peacehritik/assetcurators-os/tree/4ca9c4f442b1a0800f62773074a5d9dd02e6e073). Inspected the README, LICENSE and `connectors/typesafe.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
