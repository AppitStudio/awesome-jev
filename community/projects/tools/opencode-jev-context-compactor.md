# opencode-jev-context-compactor by Nik S. (OpenCode v2 plugin that asks Jev which old tool output still matters and trims the rest from the request, without rewriting the saved session)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Beta OpenCode v2 plugin on npm. When a request reaches 60% of the context window, when you type `/compress`, or when the agent calls its `compress` tool, it asks Jev which old tool results still matter and shortens the rest in the request sent to the model; the stored session is left alone. Jev's answers can only shorten a result; removing a call needs proof such as a repeated call or a later fix, and protected tools (todos, subagents, skills, edits, writes) are never touched. Without a key it does nothing. It vendors the listed fast-jev-compaction engine (MIT) as the v2 adapter for it.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/theOnlyBoy/opencode-jev-context-compactor) |
| Maintainer | Nik S. ([theOnlyBoy](https://github.com/theOnlyBoy)). Independently curated. |
| Format | npm package `opencode-jev-context-compactor` (beta 0.1.x, TypeScript) |
| Requirements | OpenCode v2; a TypeSafe API key in `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/theOnlyBoy/opencode-jev-context-compactor/blob/61f970081cff8865f2d313ff51afae8cf75bec41/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/vendor/fast-jev-compaction/src/client.ts`](https://github.com/theOnlyBoy/opencode-jev-context-compactor/blob/61f970081cff8865f2d313ff51afae8cf75bec41/src/vendor/fast-jev-compaction/src/client.ts) at the pinned commit. |

## When to use

- OpenCode v2 users whose long sessions fill up with stale tool output.
- Mismatch: summarising the conversation itself; it only trims old tool results.

## How it works

`src/vendor/fast-jev-compaction/src/client.ts` (vendored from fast-jev-compaction) posts keep/drop questions about each tool call to `https://api.typesafe.ai/v1/systemone`; `src/index.ts` wires it into OpenCode's request hooks. Integration evidence: [`src/vendor/fast-jev-compaction/src/client.ts`](https://github.com/theOnlyBoy/opencode-jev-context-compactor/blob/61f970081cff8865f2d313ff51afae8cf75bec41/src/vendor/fast-jev-compaction/src/client.ts).

## Get started

Add the plugin to your OpenCode config, make the key available and restart OpenCode.

```sh
# ~/.config/opencode/opencode.json
{ "plugins": ["opencode-jev-context-compactor@beta"] }
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark script: [github.com/theOnlyBoy/opencode-jev-context-compactor/blob/main/examples/bench.mjs](https://github.com/theOnlyBoy/opencode-jev-context-compactor/blob/main/examples/bench.mjs)

## Limits and data handling

Tool-call content considered for trimming goes to TypeSafe. Beta: behaviour and settings may change.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 61f970081cff](https://github.com/theOnlyBoy/opencode-jev-context-compactor/tree/61f970081cff8865f2d313ff51afae8cf75bec41). Inspected the README, LICENSE and `src/vendor/fast-jev-compaction/src/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
