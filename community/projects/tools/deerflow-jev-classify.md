# DeerFlow Jev text classification (an opt-in DeerFlow extension that gives the agent a `classify_texts` tool backed by Jev or an OpenAI-compatible chat model)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An opt-in Python plugin for ByteDance's DeerFlow agent framework that adds a `classify_texts` tool: the agent passes a list of short texts and the categories, and gets one label per item. The deployment picks the backend: Jev, with one typed Choice question per item, or an OpenAI-compatible chat endpoint returning a JSON label list per batch. It uses extension API 0.2.2 with no host code changes, is off by default, and the measurements behind the design are in DeerFlow RFC #5653.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/deer-flow/deerflow-extension-jev-classify) |
| Maintainer | [deer-flow](https://github.com/deer-flow) (DeerFlow extensions organisation; DeerFlow is [bytedance/deer-flow](https://github.com/bytedance/deer-flow)). Independently curated. |
| Format | DeerFlow extension (Python) |
| Requirements | A compatible DeerFlow deployment (extension API 0.2.2) and `TYPESAFE_API_KEY` on the Gateway process for the Jev backend (or `CLASSIFY_LLM_API_KEY` for a chat backend). |
| License | [MIT](https://github.com/deer-flow/deerflow-extension-jev-classify/blob/cc10795a27a597bdf0562a5e3e2432a000c49536/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`deerflow_extension_jev_classify/classify.py`](https://github.com/deer-flow/deerflow-extension-jev-classify/blob/cc10795a27a597bdf0562a5e3e2432a000c49536/deerflow_extension_jev_classify/classify.py) at the pinned commit. |

## When to use

- DeerFlow agents that label CSV rows or lists of short texts into categories you define.
- Mismatch: long documents or free-form answers; the tool takes a text list, not a file.

## How it works

`deerflow_extension_jev_classify/classify.py` builds one Choice question per item over the supplied categories and posts them to `https://api.typesafe.ai/v1/systemone` with `jev-latest` when `backend: jev`; labels come back to the agent as a tool result. Integration evidence: [`deerflow_extension_jev_classify/classify.py`](https://github.com/deer-flow/deerflow-extension-jev-classify/blob/cc10795a27a597bdf0562a5e3e2432a000c49536/deerflow_extension_jev_classify/classify.py).

## Get started

From DeerFlow's `backend/` directory, install the extension, export the key and enable it in the deployment config.

```sh
uv run deerflow extensions install ../examples/deerflow-extension-jev-classify --yes
export TYPESAFE_API_KEY='...'
# config: plugins: - use: deerflow_extension_jev_classify:install
#   enabled: true; config: {enabled: true, backend: jev}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- DeerFlow RFC #5653: [github.com/bytedance/deer-flow/issues/5653](https://github.com/bytedance/deer-flow/issues/5653)
- Live verification script: [github.com/deer-flow/deerflow-extension-jev-classify/blob/cc10795a27a597bdf0562a5e3e2432a000c49536/scripts/verify_live.py](https://github.com/deer-flow/deerflow-extension-jev-classify/blob/cc10795a27a597bdf0562a5e3e2432a000c49536/scripts/verify_live.py)
- DeerFlow: [github.com/bytedance/deer-flow](https://github.com/bytedance/deer-flow)

## Limits and data handling

Enabling it sends the item texts, category names and descriptions to TypeSafe (or the configured chat endpoint), billed separately from the main chat model. Keys are read only from environment variables. Restart the Gateway after configuration changes.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit cc10795a27a5](https://github.com/deer-flow/deerflow-extension-jev-classify/tree/cc10795a27a597bdf0562a5e3e2432a000c49536). Inspected the README, LICENSE and `deerflow_extension_jev_classify/classify.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
