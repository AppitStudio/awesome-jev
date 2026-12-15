# system-one-decisions by jifengwu2k (single-file, zero-dependency Python 2.7 and 3 client for System One)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A single-file Python client for TypeSafe's System One API that runs on Python 2.7 and 3, Windows XP, embedded CPython and air-gapped hosts: anything with `import json`. It covers Noul, Choice and Score questions in one stateless call and returns typed answers with probabilities. Published on PyPI as `system-one-decisions`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jifengwu2k/system-one-decisions) |
| Maintainer | [jifengwu2k](https://github.com/jifengwu2k). Independently curated. |
| Format | Python module (PyPI `system-one-decisions` 0.1.0a0) |
| Requirements | Python 2.7 or 3.x (standard library only) and a TypeSafe key. |
| License | [MIT](https://github.com/jifengwu2k/system-one-decisions/blob/7d00b6a6dccece7e850d2e17882e754629d80cd6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`system_one_decisions.py`](https://github.com/jifengwu2k/system-one-decisions/blob/7d00b6a6dccece7e850d2e17882e754629d80cd6/system_one_decisions.py) at the pinned commit. |

## When to use

- Legacy Python (2.7 or old 3.x), or locked-down hosts where the official SDK (Python 3.10+) can't be installed.
- Mismatch: modern Python projects, where the official `typesafe-sdk` is the simpler choice.

## How it works

`system_one_decisions.py` builds the System One request with only the standard library, posts it to `{base_url}/v1/systemone`, and parses the answers in question order into typed result objects (`noul`, `choice`, `confidence`, `probabilities`, `score`). Integration evidence: [`system_one_decisions.py`](https://github.com/jifengwu2k/system-one-decisions/blob/7d00b6a6dccece7e850d2e17882e754629d80cd6/system_one_decisions.py).

## Get started

Install from PyPI, or copy the single file into an old environment.

```sh
pip install system-one-decisions
# or copy system_one_decisions.py next to your script
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- PyPI: [pypi.org/project/system-one-decisions/](https://pypi.org/project/system-one-decisions/)

## Limits and data handling

Alpha release (0.1.0a0), created 2026-12-15. Unofficial. Every call sends your state to TypeSafe on your key.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 7d00b6a6dcce](https://github.com/jifengwu2k/system-one-decisions/tree/7d00b6a6dccece7e850d2e17882e754629d80cd6). Inspected the README, LICENSE and `system_one_decisions.py` at the pinned commit; the package was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
