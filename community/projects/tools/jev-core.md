# jev-core

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Shared Python client for TypeSafe Jev with API key lookup and status checks, proxy support and image preparation to Jev's size limits (README in Russian).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sawa25/jev-core) |
| Maintainer | [sawa25](https://github.com/sawa25). Independently curated. |
| Format | Python library (no license file; README in Russian) |
| Requirements | Python 3 with `requests` and `pillow`; a TypeSafe API key for live calls. |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_core/client.py`](https://github.com/sawa25/jev-core/blob/0e568283614dbdc38ea9a3afbc64df535f30e4df/jev_core/client.py) at the pinned commit. |

## When to use

- You want a small reusable Python wrapper for `/v1/systemone` that handles keys, proxies and image sizing.
- You send screenshots to Jev and need the required images header and size limits handled.

## How it works

`Jev().ask(image, {...})` posts to `https://api.typesafe.ai/v1/systemone`; `key_status()` reports missing, invalid, valid or unreachable; the proxy applies only to the TypeSafe host. Integration evidence: [`jev_core/client.py`](https://github.com/sawa25/jev-core/blob/0e568283614dbdc38ea9a3afbc64df535f30e4df/jev_core/client.py).

## Get started

```sh
git clone https://github.com/sawa25/jev-core.git
cd jev-core
python3 -m pytest -q
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/sawa25/jev-core/blob/0e568283614dbdc38ea9a3afbc64df535f30e4df/jev_core/client.py](https://github.com/sawa25/jev-core/blob/0e568283614dbdc38ea9a3afbc64df535f30e4df/jev_core/client.py)
- Project README: [github.com/sawa25/jev-core/blob/0e568283614dbdc38ea9a3afbc64df535f30e4df/README.md](https://github.com/sawa25/jev-core/blob/0e568283614dbdc38ea9a3afbc64df535f30e4df/README.md)

## Limits and data handling

Calls go to TypeSafe with your key and may incur charges. The README's install script path is the author's own machine; adapt it. Tests use fakes per the README and were not run on the review host.

## Review and maintenance

Reviewed **2026-12-22** (Europe/Sofia) at [commit 0e568283614d](https://github.com/sawa25/jev-core/tree/0e568283614dbdc38ea9a3afbc64df535f30e4df). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
