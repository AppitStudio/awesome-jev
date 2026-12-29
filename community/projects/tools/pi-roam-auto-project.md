# Auto Project for Pi Roam

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Pi Roam plugin that renames conversation sessions with DeepSeek and uses TypeSafe Jev to file each session into a project.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zhouyunsheng31/pi-roam-auto-project) |
| Maintainer | [zhouyunsheng31](https://github.com/zhouyunsheng31). Independently curated. |
| Format | Pi Roam server plugin (TypeScript) |
| Requirements | Pi Roam 1.11 or later (Node.js 26 series) with its built-in coding, harness, transcript and sessions plugins; an OpenCode Go API key; owner access to Pi Roam. |
| License | [MIT](https://github.com/zhouyunsheng31/pi-roam-auto-project/blob/5b481a3984d903cc663e2e9aee18f73b532c1c9d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [server.ts](https://github.com/zhouyunsheng31/pi-roam-auto-project/blob/5b481a3984d903cc663e2e9aee18f73b532c1c9d/server.ts) at the pinned commit. |

## When to use

- You use Pi Roam and have many unorganized coding sessions.
- You want automatic session titles and grouping by topic.

## How it works

A background loop reads each new session and asks DeepSeek for a title and summary. Jev (jev-1.16), served through OpenCode Go, then chooses an existing project, the Default project or a new project. A further DeepSeek pass merges overlapping automatically created projects, while manually created projects are left unchanged. Integration evidence: [server.ts](https://github.com/zhouyunsheng31/pi-roam-auto-project/blob/5b481a3984d903cc663e2e9aee18f73b532c1c9d/server.ts) at the pinned commit.

## Get started

Set OPENCODE_GO_API_KEY, then install from a clone of the repository:

```sh
pi-roam plugin install .
```

You can also use Plugins → Install from folder in Pi Roam and review the requested permissions. Once installed, the plugin processes existing and new sessions and may incur OpenCode Go charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/zhouyunsheng31/pi-roam-auto-project/blob/5b481a3984d903cc663e2e9aee18f73b532c1c9d/README.md)
- Jev integration: [server.ts](https://github.com/zhouyunsheng31/pi-roam-auto-project/blob/5b481a3984d903cc663e2e9aee18f73b532c1c9d/server.ts)

## Limits and data handling

On fresh state, the plugin first moves every live session to the Default project and then reclassifies them. Full main conversations, excluding tool output, go to DeepSeek, and summaries go to Jev through opencode.ai; summaries and original names are cached locally. The plugin also looks for the key in several local key files. Failed sessions are retried on a later sweep.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit 5b481a3984d9](https://github.com/zhouyunsheng31/pi-roam-auto-project/tree/5b481a3984d903cc663e2e9aee18f73b532c1c9d). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
