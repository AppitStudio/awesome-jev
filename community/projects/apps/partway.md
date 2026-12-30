# partway

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Voice control app for macOS that asks Jev about partial speech transcripts to open apps, search sites and type text.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tostechbr/partway) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [github.com/tostechbr/partway](https://github.com/tostechbr/partway) — source repository; run from source. |
| Pricing and access | Available to download and build from [source](https://github.com/tostechbr/partway) under MIT; requires your own TypeSafe API key, and Jev calls may incur [provider charges](https://typesafe.ai/pricing). Checked 2026-12-30. |
| Jev evidence | [Sources/PartwayCore/JevClient.swift](https://github.com/tostechbr/partway/blob/3b57b886abfd9df044ab3143c7884904dc303325/Sources/PartwayCore/JevClient.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [tostechbr](https://github.com/tostechbr). Independently curated. |
| Format | macOS app (Swift) |
| Platform and availability | Apple Silicon Mac, macOS 14 or later; downloadable prebuilt release, not notarized. |
| Jev's role | For each partial transcript, Jev (jev-latest) chooses the action, the app and the spoken text span to use; local code decides when to act. |
| Requirements | Apple Silicon, macOS 14+; TypeSafe API key; Microphone and Speech Recognition permissions; Accessibility permission for typing and creating notes. |
| License | [MIT](https://github.com/tostechbr/partway/blob/3b57b886abfd9df044ab3143c7884904dc303325/LICENSE) |

## When to use

- You want hands-free voice commands that start before you finish speaking.
- You want an example of acting on streaming, incremental typed decisions.

## How it works

Apple's speech recognizer turns speech into text. Each partial transcript is sent to TypeSafe's System One API in one request. The app opens another app mid-sentence only after consecutive partial transcripts agree, while searches and typing wait for a pause. Jev selects among spans of the speaker's own words and does not generate text. The client raises an error for missing or unexpected answers.

## Get started

Download partway-macos-arm64.dmg from the [latest release](https://github.com/tostechbr/partway/releases/latest) and move it to Applications. Because it is not notarized, allow the first launch under System Settings → Privacy & Security → Open Anyway. Press Option+Space, enter your Jev key and allow Microphone and Speech Recognition. Say, for example, "open the notes app". Portuguese was tested by the author by voice and English through a text probe.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/tostechbr/partway/blob/3b57b886abfd9df044ab3143c7884904dc303325/README.md)
- Jev integration: [Sources/PartwayCore/JevClient.swift](https://github.com/tostechbr/partway/blob/3b57b886abfd9df044ab3143c7884904dc303325/Sources/PartwayCore/JevClient.swift)

## Limits and data handling

Listening sends transcribed words, the frontmost app and installed app names to TypeSafe. Apple may process speech on its servers when the language lacks on-device recognition. Anyone or anything audible near the microphone can issue commands while it listens, so pause it when not in use. Each partial transcript can cause a separate billed request. The app cannot click buttons in other apps.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 3b57b886abfd](https://github.com/tostechbr/partway/tree/3b57b886abfd9df044ab3143c7884904dc303325). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
