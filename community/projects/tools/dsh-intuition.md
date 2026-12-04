# dsh-intuition by viztor (fast System One judgments inside DeepSeek Harness: a jev tool, an injected skill and a review gate)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

DeepSeek Harness plugin with three surfaces on one HTTP client: a `jev` tool for narrow `noul`, `choice` and `score` judgments, an injected skill and prompt section so the model knows when a decision model is the right tool, and an opt-in Intuition gate that reviews tool calls before they run when its permission preset is selected. Providers include TypeSafe (default `jev-latest`), Vercel AI Gateway, OpenRouter, Command Code, OpenCode and Cloudflare, plus a keyless free route.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/viztor/dsh-intuition) |
| Maintainer | [viztor](https://github.com/viztor). Independently curated. |
| Format | DeepSeek Harness plugin (JavaScript) |
| Requirements | DeepSeek Harness (`dsh`); a TypeSafe or other provider key, or the keyless default route. |
| License | [MIT](https://github.com/viztor/dsh-intuition/blob/679cf3078f16f2373d25bbc4a2c08084cae1f0a5/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/providers.js`](https://github.com/viztor/dsh-intuition/blob/679cf3078f16f2373d25bbc4a2c08084cae1f0a5/lib/providers.js) at the pinned commit. |

## When to use

- DeepSeek Harness users who want cheap typed judgments and a pre-run review of tool calls.
- Mismatch: other agent harnesses; use `jev` or `jev-mcp` there.

## How it works

`lib/providers.js` maps providers to System One endpoints (`https://api.typesafe.ai/v1/systemone` with `jev-latest` for TypeSafe); `lib/system-one.js` sends the questions and `lib/gate.js` applies the review gate. Integration evidence: [`lib/providers.js`](https://github.com/viztor/dsh-intuition/blob/679cf3078f16f2373d25bbc4a2c08084cae1f0a5/lib/providers.js).

## Get started

Add the plugin to a DeepSeek Harness profile, then set a key or use the keyless default.

```sh
dsh plugin --profile web add dsh-intuition
jev auth set --provider official   # or use the keyless default
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Changelog: [github.com/viztor/dsh-intuition/blob/main/CHANGELOG.md](https://github.com/viztor/dsh-intuition/blob/main/CHANGELOG.md)

## Limits and data handling

Questions and the context you include go to the selected provider. The keyless route's limits and data handling are the provider's.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 679cf3078f16](https://github.com/viztor/dsh-intuition/tree/679cf3078f16f2373d25bbc4a2c08084cae1f0a5). Inspected the README, LICENSE and `lib/providers.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
