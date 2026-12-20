# rift

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Coding agent where Jev decides the next action, gates machine-changing tools, detects stuck loops and judges completion, while a frontier model writes the code.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jakecyr/rift) |
| Maintainer | [jakecyr](https://github.com/jakecyr). Independently curated. |
| Format | Python coding agent (no license file) |
| Requirements | Python 3.10+, a TypeSafe key, and a writer-model key (OpenAI, Anthropic, Grok, or Ollama). |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/rift/decisions.py`](https://github.com/jakecyr/rift/blob/a9e037f01699e6ac952f47cb118b3146ab012722/src/rift/decisions.py) at the pinned commit. |

## When to use

- You want to see a coding agent split into a fast decision model and a slower writer model.
- You want hard rules in Python around Jev's tool choices.

## How it works

Jev picks the next action from the live tool menu through the official `typesafe-sdk` (`src/rift/decisions.py`); a writer model (OpenAI, Anthropic, Grok or Ollama) produces code. Integration evidence: [`src/rift/decisions.py`](https://github.com/jakecyr/rift/blob/a9e037f01699e6ac952f47cb118b3146ab012722/src/rift/decisions.py).

## Get started

Create a virtualenv, install in editable mode, and configure keys through env or config files.

```sh
git clone https://github.com/jakecyr/rift.git
cd rift
python -m venv .venv
.venv/bin/python -m pip install -e .
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/jakecyr/rift/blob/a9e037f01699e6ac952f47cb118b3146ab012722/src/rift/decisions.py](https://github.com/jakecyr/rift/blob/a9e037f01699e6ac952f47cb118b3146ab012722/src/rift/decisions.py)
- Project README: [github.com/jakecyr/rift/blob/a9e037f01699e6ac952f47cb118b3146ab012722/README.md](https://github.com/jakecyr/rift/blob/a9e037f01699e6ac952f47cb118b3146ab012722/README.md)

## Limits and data handling

No license file, so no open-source license is granted. It can run commands on your machine; review its gating rules. Needs Python 3.10+, a TypeSafe key, and a writer-model key.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit a9e037f01699](https://github.com/jakecyr/rift/tree/a9e037f01699e6ac952f47cb118b3146ab012722). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
