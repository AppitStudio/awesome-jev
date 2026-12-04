# /slopgap by Jack (OptikToolsGit) (a watcher that runs 225 fast Jev checks on a coding agent's thinking, chat and tools)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code Desktop skill that spins up a detached watcher session for your lead agent, its subagents and child sessions. Every couple of seconds it runs 225 Jev checks on recent thinking, chat, tool calls, diffs and your CLAUDE.md rules to catch invented rules, early starts, faked test results, skipped requirements, secret peeking and stray deletes, then posts to a monitor chat and can nudge, stop or just log. It includes an optional delete-guard hook, an end-of-run scoreboard and install guides for other harnesses such as Codex.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/OptikToolsGit/SLOPGAP) |
| Maintainer | [Jack (OptikToolsGit)](https://github.com/OptikToolsGit). Independently curated. |
| Format | Claude Code skill (Node.js scripts, no npm deps) |
| Requirements | Node.js 18+; Claude Code Desktop (other harnesses via guides); a TypeSafe API key. |
| License | [Apache-2.0](https://github.com/OptikToolsGit/SLOPGAP/blob/77a1998ed4d494db4f24860239600d65506446da/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`slopgap/skill/scripts/slopgap_client.mjs`](https://github.com/OptikToolsGit/SLOPGAP/blob/77a1998ed4d494db4f24860239600d65506446da/slopgap/skill/scripts/slopgap_client.mjs) at the pinned commit. |

## When to use

- People running long or overnight coding-agent sessions who want an independent watcher for drift and corner-cutting.
- Mismatch: a sandbox; it observes and nudges, it does not enforce.

## How it works

`slopgap/skill/scripts/slopgap_client.mjs` posts the checks from `slopgap_questions.mjs` to `https://api.typesafe.ai/v1/systemone` by default (opt-in self-hosted `/v1/systemone` or `/v1/decisions` servers are also supported). Integration evidence: [`slopgap/skill/scripts/slopgap_client.mjs`](https://github.com/OptikToolsGit/SLOPGAP/blob/77a1998ed4d494db4f24860239600d65506446da/slopgap/skill/scripts/slopgap_client.mjs).

## Get started

Run the setup wizard or the installer, then type `/slopgap` in a Claude Code session.

```sh
git clone https://github.com/OptikToolsGit/SLOPGAP && cd SLOPGAP
node slopgap/install.mjs --yes
# then in Claude Code Desktop: /slopgap status
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Settings guide: [github.com/OptikToolsGit/SLOPGAP/blob/main/slopgap/skill/references/SETTINGS_GUIDE.md](https://github.com/OptikToolsGit/SLOPGAP/blob/main/slopgap/skill/references/SETTINGS_GUIDE.md)

## Limits and data handling

Agent thinking, chat and tool output (redacted per its settings) go to TypeSafe. The watcher tab also uses your Claude usage. A personal tool, per the author.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 77a1998ed4d4](https://github.com/OptikToolsGit/SLOPGAP/tree/77a1998ed4d494db4f24860239600d65506446da). Inspected the README, LICENSE and `slopgap/skill/scripts/slopgap_client.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
