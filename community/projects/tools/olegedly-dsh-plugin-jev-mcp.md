# dsh-plugin-jev-mcp by olegedly (Jev as always-available MCP tools and a CLI for DeepSeek Harness, through an OpenCode Go subscription)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

DeepSeek Harness bundle that exposes Jev as MCP tools plus a `jev` command-line tool, authenticated with the OpenCode Go subscription key DSH already uses for inference, so no separate TypeSafe account is needed. It covers `noul`, `choice` and `score` questions, reports usage from the metering endpoint and can switch to other decision models (such as Gemini Decisions) where the subscription offers them. The repo also carries a bundle patch so the plugin links the checkout directly.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/olegedly/dsh-plugin-jev-mcp) |
| Maintainer | [olegedly](https://github.com/olegedly). Independently curated. |
| Format | DeepSeek Harness plugin (MCP server + CLI, Python) |
| Requirements | DeepSeek Harness; an OpenCode Go subscription key (`OPENCODE_GO_API_KEY`) in the DSH credential store or environment. |
| License | [MIT](https://github.com/olegedly/dsh-plugin-jev-mcp/blob/a8115a94ef2c9e98510adf1044093bbf1844c4b1/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/jev_client.py`](https://github.com/olegedly/dsh-plugin-jev-mcp/blob/a8115a94ef2c9e98510adf1044093bbf1844c4b1/server/jev_client.py) at the pinned commit. |

## When to use

- DeepSeek Harness users with an OpenCode Go plan who want typed decisions inside their agent.
- Mismatch: if you use TypeSafe or OpenRouter directly; pick an MCP server that talks to those.

## How it works

`server/jev_client.py` posts System One bodies to `https://opencode.ai/inference/go/systemone/v1/systemone` with `jev-1.14` and a plain `jev-client/1.0 (OpenCode Go)` user agent; `server/jev_mcp.py` wraps it as MCP tools. Integration evidence: [`server/jev_client.py`](https://github.com/olegedly/dsh-plugin-jev-mcp/blob/a8115a94ef2c9e98510adf1044093bbf1844c4b1/server/jev_client.py).

## Get started

Clone it, install it as a DSH bundle and keep your OpenCode Go key in the credential store.

```sh
git clone https://github.com/olegedly/dsh-plugin-jev-mcp && cd dsh-plugin-jev-mcp
# install as a DSH bundle (plugin_manager install_bundle) per the README
jev --help   # CLI linked to bin/jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Model facts and setup: [github.com/olegedly/dsh-plugin-jev-mcp#readme](https://github.com/olegedly/dsh-plugin-jev-mcp#readme)

## Limits and data handling

Questions and state go to OpenCode's Go inference service, which relays to Jev; usage counts against your subscription.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit a8115a94ef2c](https://github.com/olegedly/dsh-plugin-jev-mcp/tree/a8115a94ef2c9e98510adf1044093bbf1844c4b1). Inspected the README, LICENSE and `server/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
