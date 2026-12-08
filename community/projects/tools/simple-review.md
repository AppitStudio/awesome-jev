# simple-review by binbandit (a small Bun CLI where Jev flags security regressions, bugs and AI slop in your Git diff)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Bun CLI (`review`) that sends each changed hunk of your Git diff (staged, unstaged, or against a base branch) to TypeSafe Jev with typed questions about security regressions, bugs and AI-slop patterns, then prints findings sorted by severity with a stable rule ID, location, excerpt, explanation, suggested fix and the model probability. Duplicate-code findings are double-checked with a second Jev call. `--all` scans the existing `src` folder for slop instead of a diff. It compiles to a standalone executable.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/binbandit/simple-review) |
| Maintainer | [binbandit](https://github.com/binbandit). Independently curated. |
| Format | Bun CLI (TypeScript) |
| Requirements | Bun, Git, `just`, and a TypeSafe API key (`TYPESAFE_API_KEY`; `TYPESAFE_DEFAULT_MODEL` defaults to `jev-latest`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/review.ts`](https://github.com/binbandit/simple-review/blob/6c925ee7570ccb3a10ea6cc35f9bb30fa937cb15/src/review.ts) at the pinned commit. |

## When to use

- Developers who want a cheap, quick pre-commit pass over their diff for security slips, bugs and AI-generated filler.
- Mismatch: a replacement for full code review or SAST; findings are probabilistic flags.

## How it works

`src/review.ts` uses the `@typesafe-ai/sdk` client's `systemOne` call per hunk and a follow-up `verifyDuplicate` call; `src/cli.ts` requires `TYPESAFE_API_KEY` and reports the serving model. Integration evidence: [`src/review.ts`](https://github.com/binbandit/simple-review/blob/6c925ee7570ccb3a10ea6cc35f9bb30fa937cb15/src/review.ts).

## Get started

Build and install the executable with just, set your key, then run it in a repository.

```sh
git clone https://github.com/binbandit/simple-review && cd simple-review
just build && just install
export TYPESAFE_API_KEY=your-key
review --base main
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Checks and design notes: [github.com/binbandit/simple-review/blob/6c925ee7570ccb3a10ea6cc35f9bb30fa937cb15/RESEARCH.md](https://github.com/binbandit/simple-review/blob/6c925ee7570ccb3a10ea6cc35f9bb30fa937cb15/RESEARCH.md)
- Slop eval: [github.com/binbandit/simple-review/blob/6c925ee7570ccb3a10ea6cc35f9bb30fa937cb15/test/slop.eval.ts](https://github.com/binbandit/simple-review/blob/6c925ee7570ccb3a10ea6cc35f9bb30fa937cb15/test/slop.eval.ts)

## Limits and data handling

Diff hunks and surrounding lines are sent to TypeSafe. No licence file on the reviewed commit, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 6c925ee7570c](https://github.com/binbandit/simple-review/tree/6c925ee7570ccb3a10ea6cc35f9bb30fa937cb15). Inspected the README, the repository root (no licence file) and `src/review.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
