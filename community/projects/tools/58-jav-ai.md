# 58_JAV_AI by Attila Kassai (Windows framework for document and email AI flows; Jev gives the typed judgements, uncertain items go to a person)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Multilingual framework for AI flows that read invoices, other documents and emails on Windows 11: Burr orchestrates the flows, Pydantic AI (GPT) extracts data, and Jev answers the typed judgements such as document type, email intent and checks, with uncertain items routed to a person instead of being accepted silently. Data stays in a local SQLite database, work packages run through a durable job queue, and Hungarian invoice flows serve as the reference for measuring quality. Mostly Hungarian context; documentation in English.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kassaiattila/58_JEV_AI) |
| Maintainer | [kassaiattila](https://github.com/kassaiattila). Independently curated. |
| Format | Python framework + local web interface (Windows 11) |
| Requirements | Windows 11, Python, a TypeSafe API key and an OpenAI key; desktop Outlook for mailbox download. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jav/ai/jev.py`](https://github.com/kassaiattila/58_JEV_AI/blob/be35dc2b3593acfe4a01a2d38f0fecbf7da092fa/jav/ai/jev.py) at the pinned commit. |

## When to use

- Teams building auditable document and email triage where uncertain cases go to people.
- Mismatch: non-Windows hosts; the project targets Windows 11.

## How it works

`jav/ai/jev.py` is the single adapter for System One calls through `typesafe_sdk`, with a request-hash cache, model-version pinning (alias resolved to e.g. `jev-1.13.0`) and budget tracking. Integration evidence: [`jav/ai/jev.py`](https://github.com/kassaiattila/58_JEV_AI/blob/be35dc2b3593acfe4a01a2d38f0fecbf7da092fa/jav/ai/jev.py).

## Get started

Follow the README setup on Windows 11 and add your keys to `.env`.

```sh
git clone https://github.com/kassaiattila/58_JEV_AI && cd 58_JEV_AI
# Windows 11: see README for setup; copy .env.example to .env and add keys
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Changelog: [github.com/kassaiattila/58_JEV_AI/blob/main/CHANGELOG.md](https://github.com/kassaiattila/58_JEV_AI/blob/main/CHANGELOG.md)

## Limits and data handling

Documents and emails are sent to TypeSafe and OpenAI as each flow requires; the run lists paid services before it starts. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit be35dc2b3593](https://github.com/kassaiattila/58_JEV_AI/tree/be35dc2b3593acfe4a01a2d38f0fecbf7da092fa). Inspected the README, licence status (no licence file) and `jav/ai/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
