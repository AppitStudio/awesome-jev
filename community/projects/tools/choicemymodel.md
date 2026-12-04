# ChoiceMyModel by Theo Jim (Jev classifies each task so herd spawns workers on the cheapest model tier that holds up)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

CLI and library for the herd multi-agent tool: before a worker is spawned, one Jev call answers six questions about the task (task class, widest side effect, reasoning pattern, and yes/no checks such as hard to undo or touches four or more systems), and a routing table turns them into the `-k`/`-a` flags for `herd-spawn`, choosing a light, mid or frontier tier for Claude or Codex and a separate reasoning effort. Risky tasks are forced to the frontier tier. The README is in French.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/theo-jim/ChoiceMyModel) |
| Maintainer | [Theo Jim (theo-jim)](https://github.com/theo-jim). Independently curated. |
| Format | TypeScript CLI + library |
| Requirements | Node.js; a TypeSafe API key; herd with Claude Code or Codex. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/classifiers/jev.ts`](https://github.com/theo-jim/ChoiceMyModel/blob/519785d7869250178e8a61d32d4eff892e98c1b0/src/classifiers/jev.ts) at the pinned commit. |

## When to use

- herd users who want model choice per worker based on task class rather than prose rules.
- Mismatch: harnesses other than herd without adapting the output.

## How it works

`src/classifiers/jev.ts` sends the task with three `Choice` and three `Noul` questions in one call through `TypeSafeClient` (`src/typesafe.ts`) to `api.typesafe.ai/v1/systemone` (model `jev-latest`); `route()` maps the answers to a tier. Integration evidence: [`src/classifiers/jev.ts`](https://github.com/theo-jim/ChoiceMyModel/blob/519785d7869250178e8a61d32d4eff892e98c1b0/src/classifiers/jev.ts).

## Get started

Install, build and link the CLI, set your key and route a task.

```sh
git clone https://github.com/theo-jim/ChoiceMyModel && cd ChoiceMyModel
npm install && npm run build && npm link
cp .env.example .env   # TYPESAFE_API_KEY
choicemymodel "Review the auth diff" --kind codex
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Evaluation cases: [github.com/theo-jim/ChoiceMyModel/blob/main/src/evals/cases.ts](https://github.com/theo-jim/ChoiceMyModel/blob/main/src/evals/cases.ts)

## Limits and data handling

Task descriptions go to TypeSafe. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 519785d78692](https://github.com/theo-jim/ChoiceMyModel/tree/519785d7869250178e8a61d32d4eff892e98c1b0). Inspected the README, licence status (no licence file) and `src/classifiers/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
