# ralph-jev by Flávio Martil (a Ralph-style coding-agent loop that only ends when Jev agrees the work is done)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Ralph-style autonomous loop (built on the Ralph Orchestrator codebase) that reruns your coding agent (Claude Code, Codex, Gemini CLI, Kiro and others) with fresh context each iteration. When the agent says `LOOP_COMPLETE`, a judge collects workspace evidence (commits, git status, diff stat, closed tasks, events, an optional verify command) and asks Jev whether the objective is met and verified and what gap remains; a rejection tells the agent what to fix next. Jev also triages the task at start and watches for stalled loops. Secrets are redacted before anything is sent.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/flaviomartil/ralph-jev) |
| Maintainer | [Flávio Martil](https://github.com/flaviomartil). Independently curated. |
| Format | Rust CLI + Node.js judge and hook scripts |
| Requirements | Rust (edition 2024), Node.js 18+, git, at least one agent CLI, and a TypeSafe API key (`TYPESAFE_API_KEY`). |
| License | [MIT](https://github.com/flaviomartil/ralph-jev/blob/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev/lib/jev.mjs`](https://github.com/flaviomartil/ralph-jev/blob/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6/jev/lib/jev.mjs) at the pinned commit. |

## When to use

- People running long unattended coding-agent loops who want a cheap check against premature 'done'.
- Mismatch: a code reviewer; Jev judges the evidence summary, not the full code.

## How it works

`jev/lib/jev.mjs` posts the redacted evidence with `noul` and `choice` questions to `https://api.typesafe.ai/v1/systemone` (model `jev-latest` by default); `jev/ralph-jev-judge.mjs` turns the answers into a pass or fail verdict for the loop's completion judge. Integration evidence: [`jev/lib/jev.mjs`](https://github.com/flaviomartil/ralph-jev/blob/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6/jev/lib/jev.mjs).

## Get started

Clone and run the installer, which builds the binary and links the judge and hooks.

```sh
git clone https://github.com/flaviomartil/ralph-jev.git && cd ralph-jev
jev/install.sh
export TYPESAFE_API_KEY=...
ralph-jev init --backend claude
ralph-jev run -p "Add a header before the <p> tag and cover it with a test" --max-iterations 10
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Completion gate docs: [github.com/flaviomartil/ralph-jev/blob/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6/docs/concepts/completion-gate.md](https://github.com/flaviomartil/ralph-jev/blob/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6/docs/concepts/completion-gate.md)
- Jev hooks docs: [github.com/flaviomartil/ralph-jev/blob/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6/docs/concepts/jev-hooks.md](https://github.com/flaviomartil/ralph-jev/blob/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6/docs/concepts/jev-hooks.md)

## Limits and data handling

Redacted command output, commits, events and the objective go to TypeSafe. Agent CLIs bill separately. A companion project, ralph-jev-gauntlet, adds a blind critic agent.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 1d4a9a7ae39f](https://github.com/flaviomartil/ralph-jev/tree/1d4a9a7ae39fe07b8b3a895e270b1beeeed4f6c6). Inspected the README, LICENSE and `jev/lib/jev.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
