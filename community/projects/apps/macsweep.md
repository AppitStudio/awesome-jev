# MacSweep by Mohd Faizan Othman (native macOS Gmail cleaner that finds promo senders, unsubscribes and archives with undo; Jev classifies each sender)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Native Rust macOS app with a Liquid Glass interface that cleans a Gmail inbox like CCleaner: a read-only IMAP scan lists every sender with real stats, works out whether and how each can be unsubscribed (RFC 8058 one-click, mailto or a page link), and Clean unsubscribes and archives old mail with a logged Undo; nothing is deleted. Jev answers typed questions for each sender (category, still useful to you, how sales-heavy) and a cheap chat model is asked only when Jev is unsure. Safety rules (DKIM/SPF and HTTPS before clicking, never-touch locks for people, receipts, OTPs and banks) are code, not AI.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/skyjuice/MacSweep) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://github.com/skyjuice/MacSweep/releases/latest) |
| Pricing and access | Free MIT app (signed release DMG for Apple silicon, or build from source); Jev runs through your own OpenRouter key, about $0.0001 per sender by the README's estimate. Checked 2026-11-30. |
| Jev evidence | [`src/ai/jev.rs`](https://github.com/skyjuice/MacSweep/blob/2bc29148e636318260764881fcc7905d778e2e43/src/ai/jev.rs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Mohd Faizan Othman](https://github.com/skyjuice). Independently curated. |
| Format | Rust macOS app + CLI |
| Platform and availability | macOS 13+ app (Apple-silicon release DMG, or build from source); also a CLI. |
| Jev's role | Jev classifies each sender (category, still useful, sales intensity); deterministic code makes every safety decision. |
| Requirements | macOS 13+, a Gmail App Password and an OpenRouter API key (for AI classification); Rust and Xcode Command Line Tools to build from source. |
| License | [MIT](https://github.com/skyjuice/MacSweep/blob/2bc29148e636318260764881fcc7905d778e2e43/LICENSE) |

## When to use

- Gmail users on a Mac who want to unsubscribe from and archive promotional mail in bulk, with undo.
- Mismatch: non-Gmail mailboxes, or deleting mail; Clean only archives.

## How it works

`src/ai/jev.rs` posts each sender's typed questions to OpenRouter's Decisions API (`/api/alpha/decisions`) with `typesafe/jev-1.13`, escalating to an optional analyst chat model below a probability threshold. Integration evidence: [`src/ai/jev.rs`](https://github.com/skyjuice/MacSweep/blob/2bc29148e636318260764881fcc7905d778e2e43/src/ai/jev.rs).

## Get started

Download the release DMG, or build and install from source, then follow the onboarding for the App Password and OpenRouter key.

```sh
git clone https://github.com/skyjuice/MacSweep.git && cd MacSweep
./scripts/install.sh      # builds, signs and installs MacSweep.app
macsweep onboard          # App Password + OpenRouter key -> Keychain
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Screenshots: [github.com/skyjuice/MacSweep/tree/main/docs/screenshots](https://github.com/skyjuice/MacSweep/tree/main/docs/screenshots)

## Limits and data handling

Sender names, recent subject lines, a short preview and stats are sent to OpenRouter for classification (`macsweep classify --show-state` shows exactly what); secrets stay in the macOS Keychain and data in local SQLite. Early release (v0.1.0); un-notarized builds need a manual Gatekeeper override.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 2bc29148e636](https://github.com/skyjuice/MacSweep/tree/2bc29148e636318260764881fcc7905d778e2e43). Inspected the README, LICENSE and `src/ai/jev.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
