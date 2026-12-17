# Wingman by chyiiiiiiiiiiii (macOS menu-bar reply helper where Jev reads the chat and ranks drafts)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

A macOS menu-bar companion that reads the chat in front of you (Slack, Discord, Messenger, Instagram, Threads, LINE, Telegram) and suggests three replies. Jev decides what the message wants, whether and how soon to reply and which reply strategies fit, an LLM writes one draft per strategy, and Jev scores the drafts. Wingman types the one you pick; you press Enter yourself. Distinct from the listed Wingman by adrianliechti.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/chyiiiiiiiiiiii/jev-wingman) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/chyiiiiiiiiiiii/jev-wingman#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build. An OpenRouter key is required for drafting (DeepSeek V4.1 Flash by default); a TypeSafe key is optional. Usage is billed to your own keys. Checked 2026-12-17. |
| Jev evidence | [`Sources/Wingman/Brain.swift`](https://github.com/chyiiiiiiiiiiii/jev-wingman/blob/ec6ddb7c93080a3e62de648328f7fbcb0e3616a9/Sources/Wingman/Brain.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [chyiiiiiiiiiiii](https://github.com/chyiiiiiiiiiiii). Independently curated. |
| Format | macOS menu-bar app (Swift) |
| Platform and availability | macOS 14+; built from source with Xcode 16+ (`scripts/install.sh`). |
| Jev's role | Decider and ranker: Jev answers six typed questions about the last messages, the app keeps the three likeliest reply strategies (or stops when no reply is needed), and Jev scores the drafts. The LLM only writes text. |
| Requirements | macOS 14+, Xcode 16+, `brew install opencc`, an OpenRouter key, and optionally a TypeSafe key. |
| License | [MIT](https://github.com/chyiiiiiiiiiiii/jev-wingman/blob/ec6ddb7c93080a3e62de648328f7fbcb0e3616a9/LICENSE) |

## When to use

- You answer many chats on a Mac and want suggested replies you still review and send yourself.
- Mismatch: if chat content must not leave your Mac.

## How it works

`Sources/Wingman/Brain.swift` sends Jev the questions about the chat and the drafts; per the README, Jev runs through OpenRouter unless you add a TypeSafe key, which the README says makes judgments a few seconds faster. Integration evidence: [`Sources/Wingman/Brain.swift`](https://github.com/chyiiiiiiiiiiii/jev-wingman/blob/ec6ddb7c93080a3e62de648328f7fbcb0e3616a9/Sources/Wingman/Brain.swift).

## Get started

Clone and run the install script, then grant permissions and add your keys on first launch.

```sh
git clone https://github.com/chyiiiiiiiiiiii/jev-wingman.git
cd jev-wingman
./scripts/install.sh   # builds, signs and copies to /Applications
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo GIF: [github.com/chyiiiiiiiiiiii/jev-wingman/blob/ec6ddb7c93080a3e62de648328f7fbcb0e3616a9/docs/demo-en.gif](https://github.com/chyiiiiiiiiiiii/jev-wingman/blob/ec6ddb7c93080a3e62de648328f7fbcb0e3616a9/docs/demo-en.gif)

## Limits and data handling

The last 20 messages of the open chat, chat name and sender names go to TypeSafe or OpenRouter, and drafts are written by a third-party LLM. Needs Accessibility (and for LINE/Telegram, screen recording) permission. It never presses Enter. LINE and Telegram rely on OCR and have had less real-world use (per README).

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit ec6ddb7c9308](https://github.com/chyiiiiiiiiiiii/jev-wingman/tree/ec6ddb7c93080a3e62de648328f7fbcb0e3616a9). Inspected the README, LICENSE and `Sources/Wingman/Brain.swift` at the pinned commit; the app was not built or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
