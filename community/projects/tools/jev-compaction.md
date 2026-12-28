# jev-compaction

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code plugin that keeps the conversation on compaction and prunes stale tool output instead of summarizing; TypeSafe Jev scores which tool results the assistant still needs, and doubtful cases keep the original text.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jordykoppen/jev-compaction) |
| Maintainer | [jordykoppen](https://github.com/jordykoppen). Independently curated. |
| Format | Claude Code plugin (TypeScript, Bun), MIT |
| Requirements | Claude Code 2.1.274 or newer with function hooks enabled (early access); a TypeSafe API key. |
| License | [MIT](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [hooks/jev.ts](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/hooks/jev.ts), [src/compact.ts](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/src/compact.ts) at the pinned commit. |

## When to use

- You use Claude Code and want compaction that keeps exact errors, paths and constraints from old tool output.
- You want a compaction step that falls back to the built-in summary when pruning is not safe.

## How it works

On /compact and automatic compaction, hooks/jev.ts sends excerpts of tool results to TypeSafe's API and src/compact.ts shrinks results Jev scores as no longer needed to their first 300 characters plus a note. Missing scores, repeated failures or too little space freed keep the text or fall back to the built-in summary. Integration evidence: [hooks/jev.ts](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/hooks/jev.ts), [src/compact.ts](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/src/compact.ts) at the pinned commit.

## Get started

```sh
claude plugin marketplace add jordykoppen/jev-compaction
claude plugin install jev-compaction@jev-compaction
```

Set CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 and TYPESAFE_API_KEY first. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/README.md)
- Jev integration: [hooks/jev.ts](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/hooks/jev.ts)
- Jev integration: [src/compact.ts](https://github.com/jordykoppen/jev-compaction/blob/f20f1154e355a6afaef30ce919a0d3ac4d298759/src/compact.ts)

## Limits and data handling

Each compaction sends excerpts of the session to TypeSafe; the README warns that credential redaction is pattern matching and will not catch everything. The README reports results from the author's own sessions and says it has not measured whether later work improves. The idea comes from tamaratran/fast-jev-compaction, which is listed separately.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit f20f1154e355](https://github.com/jordykoppen/jev-compaction/tree/f20f1154e355a6afaef30ce919a0d3ac4d298759). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
