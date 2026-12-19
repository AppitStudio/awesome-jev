# Relay Support

[All projects](../README.md) · [Web apps](README.md#web-apps)

Multilingual customer-support agent and React playground pairing TypeSafe Jev triage with LangGraph, RAG retrieval, Gemini reply drafting, and human escalation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/its-bismay/relay-support) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/its-bismay/relay-support#readme) (source-built; no separate product site verified). |
| Pricing and access | No license file in repository (do not treat as OSI open source); self-hosted source build requires your own TypeSafe and Gemini API keys. Checked 2026-12-19. |
| Jev evidence | [`server/app/services/jev.py`](https://github.com/its-bismay/relay-support/blob/a6f2e9f79b4ebcc6e5b1e661635f715d0ef2a261/server/app/services/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [its-bismay](https://github.com/its-bismay). Independently curated. |
| Format | FastAPI + LangGraph + React customer-support workbench (no license file) |
| Platform and availability | Self-hosted web app (FastAPI backend + React frontend) |
| Jev's role | TypeSafe Jev (`Choice`/`Score`/`Noul`) triages multilingual support messages and escalation criteria; Gemini generates draft replies over RAG-retrieved history. |
| Requirements | Python 3.10+, Node.js, `TYPESAFE_API_KEY`, and a Gemini API key. |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- You want to inspect an end-to-end support-triage UI that exposes every workflow stage (Jev classification, retrieval, draft reply, escalation decision).
- You want a clear separation between Jev handling bounded triage judgments and Gemini handling response generation.

## How it works

The FastAPI backend calls TypeSafe System One via `server/app/services/jev.py` for structured `Choice`, `Score`, and `Noul` triage decisions, orchestrates RAG retrieval and Gemini response drafting in LangGraph, and surfaces each stage in a React playground. Integration evidence: [`server/app/services/jev.py`](https://github.com/its-bismay/relay-support/blob/a6f2e9f79b4ebcc6e5b1e661635f715d0ef2a261/server/app/services/jev.py).

## Get started

Clone the repository, configure your TypeSafe and Gemini API keys in the backend environment, and launch the FastAPI server and React client.

```sh
git clone https://github.com/its-bismay/relay-support.git
cd relay-support
ls -la
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- TypeSafe System One client service: [github.com/its-bismay/relay-support/blob/a6f2e9f79b4ebcc6e5b1e661635f715d0ef2a261/server/app/services/jev.py](https://github.com/its-bismay/relay-support/blob/a6f2e9f79b4ebcc6e5b1e661635f715d0ef2a261/server/app/services/jev.py)

## Limits and data handling

No LICENSE file is present on the reviewed commit; all rights are reserved by default (tagged `Source unverified`). Sends customer messages to TypeSafe and Google Gemini during live operation.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit a6f2e9f79b4e](https://github.com/its-bismay/relay-support/tree/a6f2e9f79b4ebcc6e5b1e661635f715d0ef2a261). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
