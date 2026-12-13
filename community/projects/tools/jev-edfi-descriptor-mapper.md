# Jev Ed-Fi Descriptor Mapper by Zach Walters (demo where Jev maps an Aeries student-system payload to an Ed-Fi descriptor value)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A demo page for education data integration: an Aeries payload comes in, Jev answers one choice question over the target Ed-Fi Data Standard 6.2.0 descriptor's current values, and the mapping is auto-accepted above a probability threshold or held for a person below it. The page shows the payload, the exact state and question sent to Jev with the probability for every value, and the answer; a labelled eval scores the mapper. No licence file.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zachary-walters/jev-demo-edfi-descriptors) |
| Maintainer | [Zach Walters (zachary-walters)](https://github.com/zachary-walters). Independently curated. |
| Format | Python web demo (uvicorn app, just recipes) + JSON API |
| Requirements | uv, just and a Vercel AI Gateway API key (Jev via the gateway as `typesafe-ai/jev`). Tests run without a key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/jev.py) at the pinned commit. |

## When to use

- K-12 data teams mapping student-information-system codes to Ed-Fi descriptors who want a probability per candidate and a human-review threshold.
- Mismatch: unattended production mapping without your own labelled evaluation.

## How it works

`jev.py` calls Jev's System One endpoint on Vercel AI Gateway; `mapper.py` sends the payload's non-empty fields, its source endpoint and the descriptor's definition as state, with one `choice` question whose options are only the descriptor's Ed-Fi values, then applies the acceptance threshold. Integration evidence: [`jev.py`](https://github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/jev.py).

## Get started

Clone, add your gateway key, start the app and map an example payload.

```sh
git clone https://github.com/zachary-walters/jev-demo-edfi-descriptors.git && cd jev-demo-edfi-descriptors
cp .env.example .env   # VERCEL_AI_GATEWAY_API_KEY=...
just up                # http://localhost:8780
just test              # no key needed
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev client: [github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/jev.py](https://github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/jev.py)
- Mapper: [github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/mapper.py](https://github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/mapper.py)
- Ed-Fi 6.2.0 descriptor catalog: [github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/data/edfi-descriptors-6.2.0.json](https://github.com/zachary-walters/jev-demo-edfi-descriptors/blob/1e6205af7799f994416469c330532bb76c95c141/data/edfi-descriptors-6.2.0.json)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default; reuse terms unclear). Payload fields go to Jev through Vercel AI Gateway, so use non-sensitive or de-identified records. Mappings are model judgements. Created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 1e6205af7799](https://github.com/zachary-walters/jev-demo-edfi-descriptors/tree/1e6205af7799f994416469c330532bb76c95c141). Inspected the README, the repository root (no licence file) and `jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
