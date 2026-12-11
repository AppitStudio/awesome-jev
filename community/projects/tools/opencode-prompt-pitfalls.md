# opencode-prompt-pitfalls by atomic-235 (OpenCode sidebar that flags gaps in your last prompt from twelve Jev questions)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An OpenCode V2 plugin that adds a read-only Pitfalls section to the session sidebar: it asks a decision model twelve `noul`/`choice` questions about your last message (no clear goal, scope open, no acceptance criteria, unresolved reference, contradictory requirements, irreversible action without approval, and more) and shows only problems at 0.75 confidence or higher. Model `jev-latest` via Venice (default) or TypeSafe's API, or `jev-1.13` through OpenCode's own decisions call.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/atomic-235/opencode-prompt-pitfalls) |
| Maintainer | [atomic-235](https://github.com/atomic-235). Independently curated. |
| Format | OpenCode V2 plugin (npm `opencode-prompt-pitfalls`, TypeScript) |
| Requirements | OpenCode V2 and one backend: `VENICE_API_KEY` (default), `TYPESAFE_API_KEY` (`backend: "typesafe"`), or OpenCode's built-in decisions (no key). |
| License | [MIT](https://github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/index.ts`](https://github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/src/index.ts) at the pinned commit. |

## When to use

- Getting a quick, quiet check of prompt quality (goal, scope, acceptance criteria) before an agent starts work in OpenCode.
- Mismatch: editors other than OpenCode, or prompts that must not leave the machine.

## How it works

`src/index.ts` defines the three backends (`https://api.venice.ai/api/v1/decisions`, `https://api.typesafe.ai/v1/systemone`, or `ctx.experimental.generate.decisions`), all on the System One question contract, and skips the remote call when the text looks like it contains a secret. Integration evidence: [`src/index.ts`](https://github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/src/index.ts).

## Get started

Add the plugin, then set `backend` to `typesafe` (with `TYPESAFE_API_KEY`) to call TypeSafe directly.

```sh
opencode plugin add opencode-prompt-pitfalls
# options: { "backend": "typesafe" }  with TYPESAFE_API_KEY set
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (checks, backends, options): [github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/README.md](https://github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/README.md)
- Sidebar UI: [github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/src/tui.tsx](https://github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/src/tui.tsx)
- Smoke test against a mock server: [github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/scripts/smoke.mjs](https://github.com/atomic-235/opencode-prompt-pitfalls/blob/f3ec2e703ae614a1a8854532a77db01b096b36c6/scripts/smoke.mjs)

## Limits and data handling

Your last message and up to five preceding messages (configurable) go to the chosen backend; the default backend is Venice, a third-party host, not TypeSafe. Answers are cached locally. npm version 0.1.8 on the review date.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit f3ec2e703ae6](https://github.com/atomic-235/opencode-prompt-pitfalls/tree/f3ec2e703ae614a1a8854532a77db01b096b36c6). Inspected the README, LICENSE and `src/index.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
