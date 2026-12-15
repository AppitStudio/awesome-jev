# dsh-jev by zhangxaochen (Cordis plugin suite for DeepSeek Harness: Jev tool pruning, loop and safety guards, skill routing and agent tools; npm dsh-jev 0.2.0)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A DeepSeek Harness plugin suite that adds Jev judgements around the agent loop: prune tools to the relevant few, block steps that make no progress, review risky shell and file operations, suggest one skill, trim long outputs (off by default), and give the agent `jev_ask`, `jev_rank` and `jev_check` tools. The author publishes an A/B pilot that found no clear outcome gain. This is the npm `dsh-jev` package, not the separately listed noetion/dsh-jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zhangxaochen/dsh-jev) |
| Maintainer | [zhangxaochen](https://github.com/zhangxaochen). Independently curated. |
| Format | DeepSeek Harness plugin package (TypeScript; npm dsh-jev 0.2.0) |
| Requirements | Node 22.19+ or 24+; DSH 0.1.5-rc.2 or later. `TYPESAFE_API_KEY` in `~/.dsh/.env`; without it the plugins fall back to a mock. |
| License | [MIT](https://github.com/zhangxaochen/dsh-jev/blob/b672902c82f2599b92ad75ecc9f7b9118955f815/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/typesafe-client.ts`](https://github.com/zhangxaochen/dsh-jev/blob/b672902c82f2599b92ad75ecc9f7b9118955f815/src/typesafe-client.ts) at the pinned commit. |

## When to use

- You run DeepSeek Harness agents with many tools and want cheap typed checks for pruning, loop detection and risky-command review.
- Mismatch: proven productivity gains; the author's 20-task A/B pilot found no advantage and no stable harm.

## How it works

`src/typesafe-client.ts` registers `ctx.typesafe`, batching many questions into one call to TypeSafe's System One API with timeouts, retries and a test mock. The guard, pruner and router modules hook DSH's `tools/pre-execute`, `tools/post-execute` and `system-prompt/assemble` stages. Integration evidence: [`src/typesafe-client.ts`](https://github.com/zhangxaochen/dsh-jev/blob/b672902c82f2599b92ad75ecc9f7b9118955f815/src/typesafe-client.ts).

## Get started

Add it to a DSH profile from GitHub or npm, put your key in `~/.dsh/.env`, and use the status-bar switch to turn modules on or off.

```sh
dsh plugin --profile <profile_name> add github:zhangxaochen/dsh-jev
# or: dsh plugin --profile headless add dsh-jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- A/B pilot report: [github.com/zhangxaochen/dsh-jev/blob/b672902c82f2599b92ad75ecc9f7b9118955f815/docs/pier-ab-report.md](https://github.com/zhangxaochen/dsh-jev/blob/b672902c82f2599b92ad75ecc9f7b9118955f815/docs/pier-ab-report.md)
- npm package: [www.npmjs.com/package/dsh-jev](https://www.npmjs.com/package/dsh-jev)

## Limits and data handling

Tool calls, commands and outputs are sent to TypeSafe for judgement. The safety guard is a model judgement, not a sandbox. The `desktop` DSH profile cannot install it via the CLI. Last pushed 2026-09-21.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit b672902c82f2](https://github.com/zhangxaochen/dsh-jev/tree/b672902c82f2599b92ad75ecc9f7b9118955f815). Inspected the README, LICENSE status and `src/typesafe-client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
