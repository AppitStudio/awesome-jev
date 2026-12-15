# native-dlm by brandonh-msft (Python decisions that return your own choice objects; TypeSafe key or Microsoft Foundry managed identity)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An idiomatic Python 3.13+ SDK for System One where decisions fit straight into control flow: `choose` returns the original choice object you passed in, `decide` returns a bool at your threshold, and `score` returns a number. It works with a TypeSafe API key or with Jev on Microsoft Foundry using Azure credentials, including managed identity. Published on PyPI as `native-dlm`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/brandonh-msft/native-dlm-sdks) |
| Maintainer | [brandonh-msft](https://github.com/brandonh-msft). Independently curated. |
| Format | Python package (PyPI `native-dlm` 0.1.6) |
| Requirements | Python 3.13+. A TypeSafe key, or a Microsoft Foundry deployment with Azure credentials (`native-dlm[azure]`). |
| License | [MIT](https://github.com/brandonh-msft/native-dlm-sdks/blob/9097ddbab1e242c8a68241681cfdbcda34aa1730/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`python/src/native_dlm/client.py`](https://github.com/brandonh-msft/native-dlm-sdks/blob/9097ddbab1e242c8a68241681cfdbcda34aa1730/python/src/native_dlm/client.py) at the pinned commit. |

## When to use

- Python 3.13+ code that wants decisions as ordinary `if` statements, or Azure deployments that use managed identity instead of API keys.
- Mismatch: older Python versions, or if you need batching across many states.

## How it works

`Decider` in `client.py` sends one synchronous request per call to `/v1/systemone` (TypeSafe) or `/providers/microsoft/v1/systemone` (Foundry, with an Azure token provider), validates the response and maps the answer back to your choice objects. Integration evidence: [`python/src/native_dlm/client.py`](https://github.com/brandonh-msft/native-dlm-sdks/blob/9097ddbab1e242c8a68241681cfdbcda34aa1730/python/src/native_dlm/client.py).

## Get started

Install from PyPI and make a decision inline.

```sh
pip install native-dlm            # or: uv add native-dlm
pip install "native-dlm[azure]"   # for Microsoft Foundry / managed identity
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Python guide: [github.com/brandonh-msft/native-dlm-sdks/blob/9097ddbab1e242c8a68241681cfdbcda34aa1730/python/README.md](https://github.com/brandonh-msft/native-dlm-sdks/blob/9097ddbab1e242c8a68241681cfdbcda34aa1730/python/README.md)
- PyPI: [pypi.org/project/native-dlm/](https://pypi.org/project/native-dlm/)

## Limits and data handling

Personal open-source project (MIT), not an official TypeSafe or Microsoft product, even though the maintainer handle ends in -msft. Each call is one billable request. Only the Python SDK exists so far.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 9097ddbab1e2](https://github.com/brandonh-msft/native-dlm-sdks/tree/9097ddbab1e242c8a68241681cfdbcda34aa1730). Inspected the README, Python guide, LICENSE and `python/src/native_dlm/client.py` at the pinned commit; the package was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
