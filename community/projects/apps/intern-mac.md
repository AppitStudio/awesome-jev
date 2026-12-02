# Intern by Nader Dabit (macOS launcher where Jev picks which local file, app or Chrome page you meant from a plain description)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Native macOS app opened with ⌥Space. You describe what you want the way you remember it, such as "the pdf I just downloaded" or "the typesafe pages I read today", and Intern searches your files and Chrome history locally, then Jev judges which candidate you mean on every keystroke (about 100 ms a round trip per the README). When one result clearly fits it is preselected; when several do, Intern offers to open them all and can save that group as a named workspace. Local search works without a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dabit3/intern) |
| Tags | `Source available` · `Free` · `BYOK` |
| Product homepage | [Repository README](https://github.com/dabit3/intern#readme) (source-built; no separate product site verified). |
| Pricing and access | Free download from GitHub Releases; Jev calls are billed to your own TypeSafe account. Checked 2026-12-02. |
| Jev evidence | [`Sources/JevClient.swift`](https://github.com/dabit3/intern/blob/c0bedee4b374b5f177b670016f5ff2b8e5bcf7eb/Sources/JevClient.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Nader Dabit (dabit3)](https://github.com/dabit3). Independently curated. |
| Format | Native macOS app (Swift) |
| Platform and availability | macOS (DMG from GitHub Releases, v0.2.2). |
| Jev's role | Ranks the local candidates and decides which one you meant. |
| Requirements | macOS; optional TypeSafe API key for Jev ranking. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Mac users who remember files and pages by context rather than by name.
- Mismatch: Windows or Linux; this repo is macOS only.

## How it works

`Sources/JevClient.swift` posts the query and the local candidates to `https://api.typesafe.ai/v1/systemone`; the questions and `jev-latest` model are set in `Sources/JevQuestions.swift`. Integration evidence: [`Sources/JevClient.swift`](https://github.com/dabit3/intern/blob/c0bedee4b374b5f177b670016f5ff2b8e5bcf7eb/Sources/JevClient.swift).

## Get started

Download the DMG from GitHub Releases, or build from source.

```sh
# https://github.com/dabit3/intern/releases/latest
# or build: git clone https://github.com/dabit3/intern && cd intern && ./run.sh
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Releases: [github.com/dabit3/intern/releases](https://github.com/dabit3/intern/releases)

## Limits and data handling

File names, Chrome history entries and your query go to TypeSafe when a key is set. A separate Linux/Wayland Rust port at agentdev-sh/jev-intern is not covered by this listing. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit c0bedee4b374](https://github.com/dabit3/intern/tree/c0bedee4b374b5f177b670016f5ff2b8e5bcf7eb). Inspected the README, licence status (no licence file) and `Sources/JevClient.swift` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
