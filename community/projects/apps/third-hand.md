# Third Hand by shhivv (macOS chat assistant that operates apps, with Jev choosing the control when a step is ambiguous)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

A macOS assistant you chat with: tag an app ("@Spotify play something chill") and Third Hand reads its accessibility controls, clicks and types, and checks the result, in the foreground or in the background. ChatGPT plans the steps, and Jev picks the right control when a label is ambiguous. It is built on the author's arc-cua driver, and the author describes it as a proof that Jev can be used for computer use.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shhivv/third-hand) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Repository README](https://github.com/shhivv/third-hand#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT app. Requires a ChatGPT plan that allows third-party apps (sign in with ChatGPT) and your own TypeSafe key; both are billed by their providers. Checked 2026-12-16. |
| Jev evidence | [`Sources/ThirdHand/JevClient.swift`](https://github.com/shhivv/third-hand/blob/b0ebcd758885ef6a6b5a187c97e9260b62471606/Sources/ThirdHand/JevClient.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [shhivv](https://github.com/shhivv). Independently curated. |
| Format | macOS app (Swift, v0.1.3 release; source moved on since) |
| Platform and availability | macOS 14+ on Apple Silicon (signed, notarized release v0.1.3) or an Xcode 15+ source build. |
| Jev's role | Grounding: ChatGPT plans the steps; when a step's label is ambiguous or doesn't match exactly, Jev picks the control from the candidates that fit. A TypeSafe key is required. |
| Requirements | macOS 14+ (Apple Silicon), Accessibility and Screen Recording permission, a ChatGPT plan that allows third-party apps, and a TypeSafe key (saved in Keychain). |
| License | [MIT](https://github.com/shhivv/third-hand/blob/b0ebcd758885ef6a6b5a187c97e9260b62471606/LICENSE) |

## When to use

- You want a chat-driven Mac assistant that operates apps through accessibility, including in the background.
- Mismatch: if you want Jev to plan the task; Jev only picks controls, and an OpenAI/ChatGPT account is required.

## How it works

`JevClient.swift` shortlists accessibility elements for a step and posts a grounding request to `api.typesafe.ai/v1/systemone` (`jev-latest`), then maps the chosen label back to the element. Planning goes to OpenAI through the user's ChatGPT account, and Apple Vision reads screen text locally when needed. Integration evidence: [`Sources/ThirdHand/JevClient.swift`](https://github.com/shhivv/third-hand/blob/b0ebcd758885ef6a6b5a187c97e9260b62471606/Sources/ThirdHand/JevClient.swift).

## Get started

Download the notarized release, or build from source, then grant permissions and add your keys in Settings.

```sh
git clone https://github.com/shhivv/third-hand.git
cd third-hand
./rebuild.sh   # needs Xcode 15+, a signing certificate and uv
open "Third Hand.app"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Releases: [github.com/shhivv/third-hand/releases](https://github.com/shhivv/third-hand/releases)
- arc-cua driver: [github.com/shhivv/arc-cua](https://github.com/shhivv/arc-cua)

## Limits and data handling

Not offline. Requests, app names, screen labels and step results go to OpenAI; step names and candidate labels and values go to TypeSafe. Screenshots aren't uploaded. The latest release (v0.1.3) dates from 2026-09-19, and the source has changed since.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit b0ebcd758885](https://github.com/shhivv/third-hand/tree/b0ebcd758885ef6a6b5a187c97e9260b62471606). Inspected the README, LICENSE and `Sources/ThirdHand/JevClient.swift` at the pinned commit; the app was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
