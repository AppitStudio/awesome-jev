# DeerFlow Jev context pruning (an opt-in DeerFlow extension where Jev decides which old read-only tool results can be shortened before summarisation)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An opt-in DeerFlow plugin that uses Jev to shorten clearly obsolete read-only tool results before DeerFlow's normal summarisation. Only old, successful, plain-text results of `read_file`, `grep`, `glob` and `ls` are candidates; the first message, the newest six, skill reads, errors, multimodal output, assistant and user text, and all write, bash and task calls are protected. Jev answers a Noul question per candidate given recent user goals; it runs on the lead agent once a token trigger is reached.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/deer-flow/deerflow-extension-jev-context) |
| Maintainer | [deer-flow](https://github.com/deer-flow) (DeerFlow extensions organisation; DeerFlow is [bytedance/deer-flow](https://github.com/bytedance/deer-flow)). Independently curated. |
| Format | DeerFlow extension middleware (Python) |
| Requirements | A compatible DeerFlow deployment (extension API 0.2.2) and `TYPESAFE_API_KEY` on the Gateway process. |
| License | [MIT](https://github.com/deer-flow/deerflow-extension-jev-context/blob/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`deerflow_extension_jev_context/compaction.py`](https://github.com/deer-flow/deerflow-extension-jev-context/blob/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162/deerflow_extension_jev_context/compaction.py) at the pinned commit. |

## When to use

- Long DeerFlow coding or research sessions where stale file reads fill the context window.
- Mismatch: subagents (not intercepted) or deployments that don't keep stable message IDs.

## How it works

`deerflow_extension_jev_context/compaction.py` sends bounded conversation excerpts, recent user goals and read-tool samples to `https://api.typesafe.ai/v1/systemone` with `jev-latest` Noul questions, and replaces only the results Jev marks obsolete. Integration evidence: [`deerflow_extension_jev_context/compaction.py`](https://github.com/deer-flow/deerflow-extension-jev-context/blob/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162/deerflow_extension_jev_context/compaction.py).

## Get started

Install from DeerFlow's `backend/`, export the key and enable it with a token trigger.

```sh
uv run deerflow extensions install ../examples/deerflow-extension-jev-context --yes
export TYPESAFE_API_KEY='...'
# config: plugins: - use: deerflow_extension_jev_context:install
#   enabled: true; config: {enabled: true, trigger_tokens: 60000, min_calls_between_attempts: 16}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live verification script: [github.com/deer-flow/deerflow-extension-jev-context/blob/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162/scripts/verify_live.py](https://github.com/deer-flow/deerflow-extension-jev-context/blob/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162/scripts/verify_live.py)
- Extension manifest: [github.com/deer-flow/deerflow-extension-jev-context/blob/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162/deerflow_extension_jev_context/deerflow-extension.json](https://github.com/deer-flow/deerflow-extension-jev-context/blob/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162/deerflow_extension_jev_context/deerflow-extension.json)

## Limits and data handling

Enabling it sends conversation excerpts, user goals, read-tool arguments and result samples to TypeSafe, billed separately from the main model. `configured` in the status action only means the key variable is set.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit b9ffbdf2fc4b](https://github.com/deer-flow/deerflow-extension-jev-context/tree/b9ffbdf2fc4b3d9d481cc7158483ef731e90f162). Inspected the README, LICENSE and `deerflow_extension_jev_context/compaction.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
