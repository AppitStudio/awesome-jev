# Project-FlyGate by Team FlyGate (drug-safety agent from binding prediction to adverse-event surveillance, with Jev judging the literature)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hackathon project (NVIDIA Korea Agentic AI Hackathon 2026) that follows a molecule from pre-market binding prediction to post-market adverse-event surveillance on an FAERS warehouse, built on NVIDIA NIM, Agent Skills and NemoClaw/OpenShell sandboxes. NVIDIA Nemotron writes the text; Jev handles the probability-only judgments, for example reading the top PubMed abstracts for a drug–reaction pair and judging each article's study design and whether it supports the association. Reviewed by a practising pharmacist; interface and docs are in Korean.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dr-jun/Project-FlyGate) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://project-flygate.vercel.app) |
| Pricing and access | Live demo free to view; Free source build (Apache-2.0); BYOK TypeSafe and NVIDIA costs. Checked 2026-12-03. |
| Jev evidence | [`api/_fv/literature.py`](https://github.com/dr-jun/Project-FlyGate/blob/b6f2b14857ad7fa1d7526ced0a72750103202242/api/_fv/literature.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Seong-Jun Kang (dr-jun)](https://github.com/dr-jun) and Team FlyGate. Independently curated. |
| Format | Python API + React dashboard + agent CLI |
| Platform and availability | Web dashboard (live demo on Vercel) plus a self-hosted API and agent CLI. |
| Jev's role | Judges each retrieved PubMed article for a drug–reaction pair (study design, support for the association) as typed answers. |
| Requirements | Python 3 and Node.js; a TypeSafe API key and an NVIDIA API key; zstd to fetch the FAERS data release. |
| License | [Apache-2.0](https://github.com/dr-jun/Project-FlyGate/blob/b6f2b14857ad7fa1d7526ced0a72750103202242/LICENSE) |

## When to use

- Pharmacovigilance and health-AI developers exploring where a judgment model fits next to a generative one.
- Mismatch: clinical decision-making; this is a hackathon research prototype.

## How it works

`api/_fv/literature.py` builds one state from the article titles and abstracts and asks typed questions per article through `clients.jev`, which posts to `https://api.typesafe.ai/v1/systemone`; Jev failures are recorded as not judged rather than counted against the association. Integration evidence: [`api/_fv/literature.py`](https://github.com/dr-jun/Project-FlyGate/blob/b6f2b14857ad7fa1d7526ced0a72750103202242/api/_fv/literature.py).

## Get started

Fetch the data, set your keys, run the API and the dashboard.

```sh
git clone https://github.com/dr-jun/Project-FlyGate && cd Project-FlyGate
./scripts/fetch_data.sh
# .env: TYPESAFE_API_KEY=... NVIDIA_API_KEY=...
.venv/bin/python -m uvicorn api.index:app --port 8000
cd web && npm install && npm run dev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live dashboard: [project-flygate.vercel.app](https://project-flygate.vercel.app)
- Evaluation report: [github.com/dr-jun/Project-FlyGate/blob/main/docs/EVALUATION.md](https://github.com/dr-jun/Project-FlyGate/blob/main/docs/EVALUATION.md)

## Limits and data handling

Public PubMed abstracts and FAERS-derived summaries go to TypeSafe and NVIDIA. Not medical advice.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit b6f2b14857ad](https://github.com/dr-jun/Project-FlyGate/tree/b6f2b14857ad7fa1d7526ced0a72750103202242). Inspected the README, LICENSE and `api/_fv/literature.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
