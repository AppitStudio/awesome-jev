# ARC (Auto-Reload & Compact) by Kirill Vechkasov (a BB plugin that compacts agent threads at a threshold, keeps a per-thread summary, and lets Jev decide which tool calls stay verbatim)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A plugin (Russian README, v0.3.0) for the BB agent workspace (getbb.app). When a thread's context window passes a threshold (75% by default), ARC updates an isolated English `summary_<threadId>.md` through an OpenRouter model, triggers compaction, and then re-injects a short system line so the agent rereads `AGENTS.md` and the summary. In its Jev modes, Jev looks at each tool call in the history and decides whether it or its full output must stay verbatim (paths, commands, diffs, errors), so compaction drops the noise rather than the facts. Settings cover the Jev key, URL and model, the compaction engine, and an option to sync the key to BB worker hosts.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/VKirill/bb-plugin-arc) |
| Maintainer | [Kirill Vechkasov (VKirill)](https://github.com/VKirill). Independently curated. |
| Format | BB plugin (TypeScript, Plugin SDK ≥ 0.6.49) |
| Requirements | BB ≥ 0.46, an OpenRouter key for the summaries, and a TypeSafe key for the Jev modes (default model `jev-latest`). |
| License | [Apache-2.0](https://github.com/VKirill/bb-plugin-arc/blob/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/modules/handoff/services/jev-client.ts`](https://github.com/VKirill/bb-plugin-arc/blob/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/src/modules/handoff/services/jev-client.ts) at the pinned commit. |

## When to use

- BB users running long coding-agent threads who lose paths and commands to lossy compaction.
- Mismatch: agents outside BB.

## How it works

`src/modules/handoff/services/jev-client.ts` posts the timeline of tool operations to `https://api.typesafe.ai/v1/systemone` with one Noul question per tool call ("should stay in the history verbatim") and `pruneTimelineOperationsWithJev` keeps the ones Jev marks; a probe call checks connectivity from the settings page. Integration evidence: [`src/modules/handoff/services/jev-client.ts`](https://github.com/VKirill/bb-plugin-arc/blob/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/src/modules/handoff/services/jev-client.ts).

## Get started

Install the plugin in BB, then add your Jev key and choose a compaction engine in the plugin's settings (see the README's install section).

```sh
git clone https://github.com/VKirill/bb-plugin-arc && cd bb-plugin-arc
npm ci
# install into BB per the README, then configure in BB settings:
#   compaction engine: TypeSafe Jev + native /compact
#   Jev API key, URL https://api.typesafe.ai/v1/systemone, model jev-latest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (Russian): [github.com/VKirill/bb-plugin-arc/blob/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/README.md](https://github.com/VKirill/bb-plugin-arc/blob/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/README.md)
- Plugin overview: [github.com/VKirill/bb-plugin-arc/blob/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/PLUGIN_OVERVIEW.md](https://github.com/VKirill/bb-plugin-arc/blob/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/PLUGIN_OVERVIEW.md)
- Tests: [github.com/VKirill/bb-plugin-arc/tree/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/tests](https://github.com/VKirill/bb-plugin-arc/tree/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb/tests)

## Limits and data handling

Tool-call titles and outputs from your threads are sent to TypeSafe in Jev modes, and thread content to OpenRouter for summaries. The key-sync option writes `~/.typesafe_key` (0600) on BB machines. Russian-language README and UI strings. GitHub shows the licence as "Other"; the LICENSE file names Apache-2.0. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit fc0cf8780e53](https://github.com/VKirill/bb-plugin-arc/tree/fc0cf8780e53d8155cd64ccf7275fbbd2c538fcb). Inspected the README, LICENSE and `src/modules/handoff/services/jev-client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
