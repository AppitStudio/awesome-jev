# squint by valsecchi75 (Claude Code PreToolUse hook where Jev picks which chunk of a large file to read)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Claude Code `PreToolUse` hook that intercepts a Read of a large file, asks Jev which chunk answers the current request, and rewrites the Read's `offset` and `limit` before the file is opened. Claude is told what was narrowed and how to read the rest. The author reports 184 paired runs: about 47% fewer new tokens and 37% lower cost on the reads it fires on, with the target inside the window 19 of 19 times.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/valsecchi75/squint) |
| Maintainer | [valsecchi75](https://github.com/valsecchi75). Independently curated. |
| Format | Claude Code hook (TypeScript, Node 20+) |
| Requirements | Node 20+, Claude Code, and a TypeSafe key in `TYPESAFE_API_KEY` (set once with `squint key` or by hand). |
| License | [MIT](https://github.com/valsecchi75/squint/blob/0120978c2e1aa495794390e65b13623743870665/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/valsecchi75/squint/blob/0120978c2e1aa495794390e65b13623743870665/src/jev.ts) at the pinned commit. |

## When to use

- You use Claude Code and often read long files to find one function.
- Mismatch: if you want no file text sent to a cloud model, or you work mostly in small files (the hook only fires on large reads).

## How it works

`src/jev.ts` reads the key from the environment only and sends the request plus numbered file chunks to TypeSafe as one Choice question (`jev-latest`); the hook then rewrites the Read's range to the chosen chunk. An explicit offset or limit from Claude is always respected. Integration evidence: [`src/jev.ts`](https://github.com/valsecchi75/squint/blob/0120978c2e1aa495794390e65b13623743870665/src/jev.ts).

## Get started

Clone the repository, build it and register the hook for your user, then store your key.

```sh
git clone https://github.com/valsecchi75/squint
cd squint
npm install
npm run install-hook        # writes to ~/.claude/settings.json; npm run uninstall-hook removes it
node dist/src/bin.js key    # stores TYPESAFE_API_KEY in your user environment
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README evidence section: [github.com/valsecchi75/squint/blob/0120978c2e1aa495794390e65b13623743870665/README.md#the-evidence](https://github.com/valsecchi75/squint/blob/0120978c2e1aa495794390e65b13623743870665/README.md#the-evidence)
- Windows one-file installer: [github.com/valsecchi75/squint/blob/0120978c2e1aa495794390e65b13623743870665/install.bat](https://github.com/valsecchi75/squint/blob/0120978c2e1aa495794390e65b13623743870665/install.bat)

## Limits and data handling

Chunks of the files Claude reads go to TypeSafe. The install writes to your user-level Claude Code settings, so it applies to every project until removed. The README marks it beta and explains what its measurements don't show; numbers are the author's and were not re-run here. Last push 2026-09-21.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 0120978c2e1a](https://github.com/valsecchi75/squint/tree/0120978c2e1aa495794390e65b13623743870665). Inspected the README, LICENSE and `src/jev.ts` at the pinned commit; the hook was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
