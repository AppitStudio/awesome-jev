# fast-jev-turning by shengsuan (Claude Code hook: Jev checks whether a new request is unrelated to the session and offers to start a fresh one)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code hook plugin. On each prompt, Jev judges whether the new request is related to the current conversation; above a threshold it holds the request and asks you to reply 1 (run `/clear` in the current tmux pane and resend the request) or 2 (continue). This avoids carrying unrelated history that wastes tokens. Tracks idle/busy state per session to avoid repeat checks; outside tmux it falls back to a manual prompt. Chinese README.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shengsuan/fast-jev-turning) |
| Maintainer | [shengsuan](https://github.com/shengsuan). Independently curated. |
| Format | TypeScript Claude Code hook (Node.js) |
| Requirements | Node.js, Claude Code, tmux for automatic switching; a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/turning.ts`](https://github.com/shengsuan/fast-jev-turning/blob/0a6ac007c9ea6533be4b440c88da326756220951/src/turning.ts) at the pinned commit. |

## When to use

- Claude Code users who often switch topics in one long session.
- Mismatch: other agents; it is built for Claude Code hooks.

## How it works

`src/turning.ts` posts the recent history and new prompt to `https://api.typesafe.ai/v1/systemone` (configurable base URL) from the `UserPromptSubmit` hook. Integration evidence: [`src/turning.ts`](https://github.com/shengsuan/fast-jev-turning/blob/0a6ac007c9ea6533be4b440c88da326756220951/src/turning.ts).

## Get started

Build it, copy it into Claude Code's plugin folder and merge the hook config from `settings.json`.

```sh
git clone https://github.com/shengsuan/fast-jev-turning && cd fast-jev-turning
npm install && npm run build
# copy to ~/.claude/plugins/fast-jev-turning and merge settings.json hooks into ~/.claude/settings.json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hook logic: [github.com/shengsuan/fast-jev-turning/blob/main/src/turning.ts](https://github.com/shengsuan/fast-jev-turning/blob/main/src/turning.ts)

## Limits and data handling

Recent conversation text and your new prompt are sent to TypeSafe. Auto-switching drives tmux keystrokes. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 0a6ac007c9ea](https://github.com/shengsuan/fast-jev-turning/tree/0a6ac007c9ea6533be4b440c88da326756220951). Inspected the README, licence status (no licence file) and `src/turning.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
