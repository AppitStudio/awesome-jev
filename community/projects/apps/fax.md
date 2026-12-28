# Fax

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Keyboard-first native Gmail client for macOS, written in Rust on GPUI, with optional TypeSafe Jev sorting of the 50 newest inbox threads into "Action required" and "Everything else" and plain-language smart filters.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dlhck/fax) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [fax.dlhck.com](https://fax.dlhck.com) — product site; downloads from GitHub releases. |
| Pricing and access | Free download and source build (Apache-2.0). Needs your own Google OAuth client to read mail; Jev sorting is optional and needs your own TypeSafe key. Checked 2026-12-28. |
| Jev evidence | [src/jev.rs](https://github.com/dlhck/fax/blob/3485a8c97da23bd2314c3941cf82ed844f4dc05e/src/jev.rs), [docs/triage.md](https://github.com/dlhck/fax/blob/3485a8c97da23bd2314c3941cf82ed844f4dc05e/docs/triage.md) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. The public repository was found through the author's X post ([post](https://x.com/dlhck_/status/2137430717403439461)). |
| Maintainer | [dlhck](https://github.com/dlhck). Independently curated. |
| Format | Native macOS app (Rust, GPUI), Apache-2.0 |
| Platform and availability | macOS 13 or later on Apple silicon; signed DMG releases on GitHub (latest 0.12.0, 2026-12-26) or a source build with Rust. |
| Jev's role | With a Jev key, src/jev.rs sends the newest message of each of the 50 newest inbox threads to `https://api.typesafe.ai/v1/systemone` (model jev-latest) with a noul question for "needs my action" and a choice question for the category; threads at or above 0.5 go to "Action required". Smart filters described in plain words are matched by Jev as well. |
| Requirements | macOS 13+ on Apple silicon; your own Google OAuth client; a TypeSafe API key for optional Jev sorting and smart filters. |
| License | [Apache-2.0](https://github.com/dlhck/fax/blob/3485a8c97da23bd2314c3941cf82ed844f4dc05e/LICENSE) |

## When to use

- You want a keyboard-first Gmail client on a Mac that can sort new mail by whether it needs your action.
- You want plain-language smart filters that Jev matches against recent inbox threads.

## How it works

Fax syncs Gmail locally and keeps working offline. When Jev is configured, each triaged thread gets a needs-action probability and a category; threads that need no action get a Fax/<Category> Gmail label, and answers are cached until a thread gets a new message. Smart filters start in Preview and log any change they make so it can be undone.

## Get started

Download Fax-<version>.dmg from the latest GitHub release, or run the demo mail without an account:

```sh
cargo run --release -- --demo inbox
```

See docs/setup.md for the Google client and the Jev key. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/dlhck/fax/blob/3485a8c97da23bd2314c3941cf82ed844f4dc05e/README.md)
- docs/setup.md: [docs/setup.md](https://github.com/dlhck/fax/blob/3485a8c97da23bd2314c3941cf82ed844f4dc05e/docs/setup.md)
- Jev integration: [src/jev.rs](https://github.com/dlhck/fax/blob/3485a8c97da23bd2314c3941cf82ed844f4dc05e/src/jev.rs)
- Jev integration: [docs/triage.md](https://github.com/dlhck/fax/blob/3485a8c97da23bd2314c3941cf82ed844f4dc05e/docs/triage.md)

## Limits and data handling

Early development. Fax has no server or analytics; it talks to Google, to GitHub for updates, and to TypeSafe only when a Jev key is added. Mail text sent for triage goes to TypeSafe, and calls may incur charges. Smart filters run only while Fax is open and only on the 50 newest inbox threads.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit 3485a8c97da2](https://github.com/dlhck/fax/tree/3485a8c97da23bd2314c3941cf82ed844f4dc05e). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
