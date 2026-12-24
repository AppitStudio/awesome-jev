# model-router by emoubarak (Claude Code plugin that picks the model and effort for each prompt with Jev)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code plugin that classifies each prompt with TypeSafe Jev into one of four model-and-effort levels (Haiku low, Sonnet medium, Opus medium, Opus xhigh) and switches accordingly.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/emoubarak/model-router) |
| Maintainer | [emoubarak](https://github.com/emoubarak). Independently curated. |
| Format | Claude Code plugin (TypeScript/Python build; MIT) |
| Requirements | Claude Code with plugin support, Python 3 for the build script, and a TypeSafe API key for automatic routing. |
| License | [MIT](https://github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`variants/default/settings.json`](https://github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/variants/default/settings.json) at the pinned commit. |

## When to use

- You want small prompts handled by cheaper Claude models and hard prompts escalated automatically.
- You want routing that never downgrades the model inside a conversation, to preserve prompt caching.

## How it works

On each prompt the plugin sends the prompt plus the end of the previous assistant message to `https://api.typesafe.ai/v1/systemone` (`jev-latest`) for classification, then selects model and effort. Inside a conversation the model only moves up; unsure verdicts move up one level. Prompts mentioning a password go to Opus without being sent, and token-shaped strings are masked. Integration evidence: [`variants/default/settings.json`](https://github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/variants/default/settings.json).

## Get started

```sh
git clone https://github.com/emoubarak/model-router
cd model-router
python3 tools/build.py
claude --plugin-dir dist/model-router
```

Without `TYPESAFE_API_KEY` nothing is sent and your `/model` choice stays. Classification sends prompt text to TypeSafe and may incur charges. Not installed on the review host.

## Examples and demos

- Router settings with TypeSafe endpoint: [github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/variants/default/settings.json](https://github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/variants/default/settings.json)
- Build script: [github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/tools/build.py](https://github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/tools/build.py)
- Project README: [github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/README.md](https://github.com/emoubarak/model-router/blob/e39f30267173cfa8a76da920e04fcbe417a04a4a/README.md)

## Limits and data handling

Masking is pattern matching and may miss secrets. Routing decisions are Jev classifications and can be wrong; manual `/model` choices turn routing off. Distinct from the author's claude-skill-router.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit e39f30267173](https://github.com/emoubarak/model-router/tree/e39f30267173cfa8a76da920e04fcbe417a04a4a). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
