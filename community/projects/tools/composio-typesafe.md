# composio-typesafe (Composio provider that lets Jev pick and run a Composio tool from a plain-language request)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Official Composio provider package: it compiles your Composio tools into Jev questions, asks Jev which tool fits a plain-language request and binds closed-set arguments (enums, booleans, enum arrays), then returns a `call`, a `partial` call where you supply free-text arguments, or an `abstain`, each with a confidence. `execute` runs the decision through Composio. Async support via `adecide`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ComposioHQ/composio) |
| Maintainer | [Composio (ComposioHQ)](https://github.com/ComposioHQ). Independently curated. |
| Format | Python package (`composio-typesafe` on PyPI) |
| Requirements | Python; `composio`, `composio-typesafe` and `typesafe-sdk` 0.6.x; `COMPOSIO_API_KEY` and `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/ComposioHQ/composio/blob/b70ccf3c922de42be60c2471ba3b39da453d32e7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/GitTrend0x/status/2128482035522064806)). |
| Jev evidence | [`python/providers/typesafe/composio_typesafe/provider.py`](https://github.com/ComposioHQ/composio/blob/b70ccf3c922de42be60c2471ba3b39da453d32e7/python/providers/typesafe/composio_typesafe/provider.py) at the pinned commit. |

## When to use

- Agents that pick among a known set of Composio tools and want a fast, scored choice with an explicit abstain.
- Mismatch: requests that need free-text arguments written for you; Jev leaves those to you.

## How it works

`composio_typesafe/compile.py` turns tool schemas into Jev choice questions, `decide.py` and `provider.py` call `TypeSafeClient` / `AsyncTypeSafeClient` and assemble the call, partial or abstain result. Integration evidence: [`python/providers/typesafe/composio_typesafe/provider.py`](https://github.com/ComposioHQ/composio/blob/b70ccf3c922de42be60c2471ba3b39da453d32e7/python/providers/typesafe/composio_typesafe/provider.py).

## Get started

Install the three packages, set both keys and call `decide`.

```sh
pip install composio composio-typesafe typesafe-sdk==0.6.0
export COMPOSIO_API_KEY=... TYPESAFE_API_KEY=...
# provider = TypesafeProvider(); composio = Composio(provider=provider)
# decision = provider.decide(tool_set, "List the closed issues of composio")
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Provider docs: [github.com/ComposioHQ/composio/blob/main/docs/content/docs/providers/typesafe.mdx](https://github.com/ComposioHQ/composio/blob/main/docs/content/docs/providers/typesafe.mdx)
- Tool-selection example: [github.com/ComposioHQ/composio/blob/main/docs/content/examples/typesafe-tool-selection.mdx](https://github.com/ComposioHQ/composio/blob/main/docs/content/examples/typesafe-tool-selection.mdx)

## Limits and data handling

The request and the compiled tool descriptions go to TypeSafe; executed tools run through Composio under your account. Pins `typesafe-sdk` to 0.6.x because 0.6.0 was a breaking release.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit b70ccf3c922d](https://github.com/ComposioHQ/composio/tree/b70ccf3c922de42be60c2471ba3b39da453d32e7). Inspected the provider README, the MIT LICENSE, `composio_typesafe/` and the docs pages in a sparse checkout at the pinned commit, and confirmed `composio-typesafe` on PyPI; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
