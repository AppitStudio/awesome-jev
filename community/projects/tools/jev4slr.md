# Jev4SLR by Eugene Syriani (a Python CLI for systematic-review title and abstract screening with Jev, with reproducible experiment runs)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A research CLI that screens articles for systematic literature reviews with Jev, as a Noul (include probability) or a Choice (include, exclude, maybe). It validates datasets and screening protocols, draws seeded stratified samples, binds each experiment's sample, prompt, model and settings by fingerprint, resumes runs and exports results; human reference decisions stay local. A MockJev mode returns deterministic synthetic answers for offline testing.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/esyriani/Jev4SLR) |
| Maintainer | [Eugene Syriani](https://github.com/esyriani). Independently curated. |
| Format | Python CLI (HTTPX) |
| Requirements | Python 3.10+, your own article set and reference decisions (the README uses a PromptSR research snapshot), and an OpenRouter API key (Jev is called as `typesafe/jev-1.14`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_screening/client.py`](https://github.com/esyriani/Jev4SLR/blob/2773cc9ca4f443c8505344ed888345c53671987a/src/jev_screening/client.py) at the pinned commit. |

## When to use

- Software-engineering and other researchers testing whether a decision model can pre-screen papers for a systematic review.
- Mismatch: a ready review tool with a UI; it is an experiment harness.

## How it works

`src/jev_screening/client.py` posts to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with `typesafe/jev-1.14`, captures cache headers and the returned build as evidence, and validates every response envelope. Integration evidence: [`src/jev_screening/client.py`](https://github.com/esyriani/Jev4SLR/blob/2773cc9ca4f443c8505344ed888345c53671987a/src/jev_screening/client.py).

## Get started

Install in a virtual environment, validate your articles and references, then screen one article as a dry run or with the mock.

```sh
git clone https://github.com/esyriani/Jev4SLR.git && cd Jev4SLR
python3 -m venv .venv && . .venv/bin/activate && pip install -e '.[test]'
python -m jev_screening screen --article-id SYN-001 --title '...' --abstract '...' --protocol protocol.txt --primitive noul --dry-run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Schema: [github.com/esyriani/Jev4SLR/blob/2773cc9ca4f443c8505344ed888345c53671987a/src/jev_screening/schema.sql](https://github.com/esyriani/Jev4SLR/blob/2773cc9ca4f443c8505344ed888345c53671987a/src/jev_screening/schema.sql)
- Changelog: [github.com/esyriani/Jev4SLR/blob/2773cc9ca4f443c8505344ed888345c53671987a/CHANGELOG.md](https://github.com/esyriani/Jev4SLR/blob/2773cc9ca4f443c8505344ed888345c53671987a/CHANGELOG.md)

## Limits and data handling

Titles and abstracts go to OpenRouter and TypeSafe. It's research code; screening accuracy depends on your protocol and sample. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 2773cc9ca4f4](https://github.com/esyriani/Jev4SLR/tree/2773cc9ca4f443c8505344ed888345c53671987a). Inspected the README, the repository root (no licence file) and `src/jev_screening/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
