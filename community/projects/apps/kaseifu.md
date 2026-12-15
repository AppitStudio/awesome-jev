# Kaseifu by routeflags (macOS file organizer CLI where Jev picks which existing folder a file belongs in)

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

A Rust command-line tool for macOS that answers "where does this file belong?". It reads file metadata, Spotlight attributes and extracted text, finds folders that already exist, and asks Jev which one fits. It is a dry run by default, moves only with `--execute`, journals every move in SQLite with `undo`, and never deletes files.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/routeflags/kaseifu) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/routeflags/kaseifu#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build under MIT; Jev calls are billed to your own TypeSafe key. The README's `cargo install kaseifu` path was not found on crates.io at review time; use the Homebrew tap or a source build. Checked 2026-12-16. |
| Jev evidence | [`src/classifier/jev.rs`](https://github.com/routeflags/kaseifu/blob/d28c7942b5d2ca38c2203e5d7541154b93b22656/src/classifier/jev.rs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/routeflags/status/2132896641921454549)). |
| Maintainer | [routeflags](https://github.com/routeflags) (smapira). Independently curated. |
| Format | macOS CLI (Rust + Swift bridge, v0.17.0) |
| Platform and availability | macOS command line (Rust with a Swift bridge; source build needs Xcode 26 or later), Homebrew tap or source build. |
| Jev's role | Classifier: Jev picks one of the folders that Spotlight already found and returns a confidence; below the threshold Kaseifu asks instead of moving. Discovery, moves, journal and undo are code. |
| Requirements | macOS, Xcode 26+ for a source build (or the Homebrew tap), and a TypeSafe key (stored in the macOS Keychain by default). |
| License | [MIT](https://github.com/routeflags/kaseifu/blob/d28c7942b5d2ca38c2203e5d7541154b93b22656/LICENSE) |

## When to use

- You want a messy Desktop or Downloads folder filed into folders you already have, with a dry run first and undo afterwards.
- Mismatch: Linux or Windows, or if you don't want file text sent to a cloud classifier.

## How it works

`src/classifier/jev.rs` sends the file's own text and the candidate folder names to `api.typesafe.ai/v1/systemone` (default model `jev-latest`) and validates that the answer is one of the offered folders. Jev cannot invent a destination, and it never sees candidate folder contents or full paths. Integration evidence: [`src/classifier/jev.rs`](https://github.com/routeflags/kaseifu/blob/d28c7942b5d2ca38c2203e5d7541154b93b22656/src/classifier/jev.rs).

## Get started

Install from the Homebrew tap (it builds from source), check the setup, then classify a file without moving it.

```sh
brew tap routeflags/tap
brew trust --formula routeflags/tap/kaseifu
brew install kaseifu
kaseifu doctor
kaseifu classify ~/Desktop/example.pdf          # dry run, moves nothing
kaseifu organize ~/Desktop/example.pdf --execute # move, journaled; `kaseifu undo` reverts
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Safety rules: [github.com/routeflags/kaseifu/blob/d28c7942b5d2ca38c2203e5d7541154b93b22656/documents/reference/safety.md](https://github.com/routeflags/kaseifu/blob/d28c7942b5d2ca38c2203e5d7541154b93b22656/documents/reference/safety.md)
- Usage guide: [github.com/routeflags/kaseifu/blob/d28c7942b5d2ca38c2203e5d7541154b93b22656/documents/guides/usage.md](https://github.com/routeflags/kaseifu/blob/d28c7942b5d2ca38c2203e5d7541154b93b22656/documents/guides/usage.md)
- Launch post on X (Japanese): [x.com/routeflags/status/2132896641921454549](https://x.com/routeflags/status/2132896641921454549)

## Limits and data handling

Each classified file's text and the candidate folder names go to TypeSafe. File bytes leave the Mac only through the separate `upload --execute` command (Amazon S3). The README describes Apple's on-device model as a second source of file meaning. Single maintainer; frequent releases.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit d28c7942b5d2](https://github.com/routeflags/kaseifu/tree/d28c7942b5d2ca38c2203e5d7541154b93b22656). Inspected the README, LICENSE, safety notes and `src/classifier/jev.rs` at the pinned commit; nothing was built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
