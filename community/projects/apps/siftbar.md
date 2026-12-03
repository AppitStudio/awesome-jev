# SiftBar by kaboyo (macOS menu bar feed reader for fellowships, scholarships, jobs and grants, with an optional Jev filter)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

macOS 13+ menu bar app that watches RSS and Atom feeds across Fellowships, Scholarships, Remote & AI Jobs, Research Grants and custom channels, with keyword filters and native notifications for new matches. An optional per-channel Jev Sieve asks whether each item is a real opportunity, which track it fits and how well it fits your criteria, with Balanced (60%) or Strict (80%) thresholds. Calls go straight to TypeSafe with a key in the Keychain, or through an included proxy (Node or Cloudflare Worker) so the key stays off the Mac. Derived from GrantBar.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kaboyo/sift-bar) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://github.com/kaboyo/sift-bar/releases/latest) |
| Pricing and access | Free AGPL-3.0 app and DMG; Jev calls use your own TypeSafe key. Checked 2026-12-04. |
| Jev evidence | [`Sources/SiftBarCore/JevSieve.swift`](https://github.com/kaboyo/sift-bar/blob/74f653bc1f3df0d4d0dcf00374472ad081d6a43d/Sources/SiftBarCore/JevSieve.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [kaboyo](https://github.com/kaboyo). Independently curated. |
| Format | Swift macOS menu bar app + optional proxy relay |
| Platform and availability | macOS 13+ menu bar app; DMG on GitHub Releases (v1.1.0, 2026-12-03) or build from source. |
| Jev's role | Decides whether each feed item is an opportunity, which track it belongs to and how well it fits; items under the threshold are hidden. |
| Requirements | macOS 13+; a TypeSafe API key for the Jev Sieve (keyword filters work without one). |
| License | [AGPL-3.0](https://github.com/kaboyo/sift-bar/blob/74f653bc1f3df0d4d0dcf00374472ad081d6a43d/LICENSE) |

## When to use

- Students, researchers and job seekers who follow many opportunity feeds and want fewer, better notifications.
- Mismatch: Windows or Linux; it is a native macOS app.

## How it works

`Sources/SiftBarCore/JevSieve.swift` sends `noul` (`is_opportunity`), `choice` (`track`) and `score` (`fit`) questions to `https://api.typesafe.ai/v1/systemone` (default model `jev-latest`) or to the relay in `proxy/server.mjs` / `proxy/worker.js`. Integration evidence: [`Sources/SiftBarCore/JevSieve.swift`](https://github.com/kaboyo/sift-bar/blob/74f653bc1f3df0d4d0dcf00374472ad081d6a43d/Sources/SiftBarCore/JevSieve.swift).

## Get started

Download the DMG from Releases, or run the tests and build from source.

```sh
git clone https://github.com/kaboyo/sift-bar && cd sift-bar
bash test.sh
bash build.sh
# Manage Sieves -> set mode and paste your TypeSafe key (stored in the Keychain)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Releases: [github.com/kaboyo/sift-bar/releases](https://github.com/kaboyo/sift-bar/releases)
- Proxy relay: [github.com/kaboyo/sift-bar/tree/main/proxy](https://github.com/kaboyo/sift-bar/tree/main/proxy)

## Limits and data handling

With the Sieve on, feed item titles and summaries go to TypeSafe (directly or through your relay). Feed sources are third-party sites. Whether the DMG is notarised was not checked.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 74f653bc1f3d](https://github.com/kaboyo/sift-bar/tree/74f653bc1f3df0d4d0dcf00374472ad081d6a43d). Inspected the README, LICENSE and `Sources/SiftBarCore/JevSieve.swift` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
