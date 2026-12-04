# jev-cli by 2b3pro (yes/no, choice, score and gate decisions from your shell)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Unofficial Bun CLI for Jev built for pipes: `ask`, `choose` and `score` print a probability, label or score (with `--raw` for scripts), `gate` exits 0 or 1 against a threshold, `run` applies a YAML preset of several questions, and `batch` streams JSONL in and out. A `--dry-run` flag shows the exact request before you spend tokens.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/2b3pro/jev-cli) |
| Maintainer | [2b3pro](https://github.com/2b3pro). Independently curated. |
| Format | Bun/TypeScript CLI |
| Requirements | Bun; a TypeSafe API key (environment variable or macOS Keychain). |
| License | [MIT](https://github.com/2b3pro/jev-cli/blob/08acdb55cd474b72894e35a819ac660a0d0dbc3f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/client.ts`](https://github.com/2b3pro/jev-cli/blob/08acdb55cd474b72894e35a819ac660a0d0dbc3f/src/client.ts) at the pinned commit. |

## When to use

- Shell users who want Jev decisions in scripts, cron jobs or jq pipelines.
- Mismatch: a GUI or library API.

## How it works

`src/client.ts` sends the piped text and the questions through `TypeSafeClient` from `@typesafe-ai/sdk`; `src/cli.ts` and `src/batch.ts` map the answers to output and exit codes. Integration evidence: [`src/client.ts`](https://github.com/2b3pro/jev-cli/blob/08acdb55cd474b72894e35a819ac660a0d0dbc3f/src/client.ts).

## Get started

Install with Bun, link the `jev` command and pipe text into it.

```sh
git clone https://github.com/2b3pro/jev-cli && cd jev-cli
bun install && bun link
export TYPESAFE_API_KEY=...
jev choose "Which team?" billing technical sales --raw < msg.txt
jev gate "Needs a reply?" --min 0.7 -q < msg.txt && echo reply
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Quick start: [github.com/2b3pro/jev-cli/blob/main/QUICKSTART.md](https://github.com/2b3pro/jev-cli/blob/main/QUICKSTART.md)

## Limits and data handling

Piped text goes to TypeSafe. Unofficial; not affiliated with TypeSafe.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 08acdb55cd47](https://github.com/2b3pro/jev-cli/tree/08acdb55cd474b72894e35a819ac660a0d0dbc3f). Inspected the README, LICENSE and `src/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
