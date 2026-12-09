# DeerFlow Jev content screening (an opt-in DeerFlow middleware that asks Jev whether fetched web, search and MCP results contain assistant-directed instructions, and adds a warning)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An opt-in DeerFlow extension for RFC #5737. Its middleware screens a bounded excerpt of each `web_fetch`, `web_search`, `image_search`, `web_capture` and MCP tool result with one Jev Noul question about instructions aimed at the assistant. When the score reaches the threshold, a fixed advisory warning is prepended to that tool result before the next model call. It never blocks tools or authorises actions, and doesn't guarantee the model will ignore an injected instruction.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/deer-flow/deerflow-extension-jev-screening) |
| Maintainer | [deer-flow](https://github.com/deer-flow) (DeerFlow extensions organisation; DeerFlow is [bytedance/deer-flow](https://github.com/bytedance/deer-flow)). Independently curated. |
| Format | DeerFlow extension middleware (Python) |
| Requirements | A compatible DeerFlow deployment and `TYPESAFE_API_KEY` on the Gateway process (model `jev-latest` by default; endpoint configurable, HTTPS or loopback only). |
| License | [MIT](https://github.com/deer-flow/deerflow-extension-jev-screening/blob/2a145b06c1c2d94f2a157eaea5097badc62010f2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`deerflow_extension_jev_screening/screener.py`](https://github.com/deer-flow/deerflow-extension-jev-screening/blob/2a145b06c1c2d94f2a157eaea5097badc62010f2/deerflow_extension_jev_screening/screener.py) at the pinned commit. |

## When to use

- DeerFlow deployments that browse or call MCP tools and want a cheap prompt-injection warning layer.
- Mismatch: a security boundary; it is advisory only and doesn't block anything.

## How it works

`deerflow_extension_jev_screening/screener.py` posts the excerpt with one Noul question to `https://api.typesafe.ai/v1/systemone`; the middleware records flagged tool-call IDs and rewrites only those tool messages with the warning in `before_model`. Integration evidence: [`deerflow_extension_jev_screening/screener.py`](https://github.com/deer-flow/deerflow-extension-jev-screening/blob/2a145b06c1c2d94f2a157eaea5097badc62010f2/deerflow_extension_jev_screening/screener.py).

## Get started

Install from DeerFlow's `backend/`, export the key and enable it with a threshold.

```sh
uv run deerflow extensions install ../examples/deerflow-extension-jev-screening --yes
export TYPESAFE_API_KEY='...'
# config: plugins: - use: deerflow_extension_jev_screening:install
#   enabled: true; config: {enabled: true, threshold: 0.5, max_excerpt_chars: 4000}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- DeerFlow RFC #5737: [github.com/bytedance/deer-flow/issues/5737](https://github.com/bytedance/deer-flow/issues/5737)
- Tests: [github.com/deer-flow/deerflow-extension-jev-screening/tree/2a145b06c1c2d94f2a157eaea5097badc62010f2/tests](https://github.com/deer-flow/deerflow-extension-jev-screening/tree/2a145b06c1c2d94f2a157eaea5097badc62010f2/tests)

## Limits and data handling

Enabling it is consent to send up to `max_excerpt_chars` of each eligible tool result (at most eight messages per call) to TypeSafe; it runs outside DeerFlow's truncation and sanitisation, though PII redaction applies when enabled. Each screened message is a separate billable request.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 2a145b06c1c2](https://github.com/deer-flow/deerflow-extension-jev-screening/tree/2a145b06c1c2d94f2a157eaea5097badc62010f2). Inspected the README, LICENSE and `deerflow_extension_jev_screening/screener.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
