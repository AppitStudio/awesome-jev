# Edge Hybrid Agent by knarayanareddy (an on-device plus cloud AI agent for Android where Jev routes prompts and guards tools)

[All projects](../README.md) · [Android apps](README.md#android-apps)

An Android agent that pairs on-device inference (MediaPipe / LiteRT) with cloud models through OpenRouter, Anthropic or Gemini. Before dispatch Jev scores prompt complexity, risk and token budget to pick the tier, blocks destructive tool actions, prunes tools, and checks answers afterwards; the app also keeps a learning ledger and supports MCP.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/knarayanareddy/edge-hybrid-agent) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/knarayanareddy/edge-hybrid-agent#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file); cloud model and Jev calls on your own keys. Checked 2026-12-05. |
| Jev evidence | [`app/src/main/java/com/edgehybrid/agent/jev/JevClient.kt`](https://github.com/knarayanareddy/edge-hybrid-agent/blob/fa244902d0f5acb0eb6f3ecbbf5e25574867b5a2/app/src/main/java/com/edgehybrid/agent/jev/JevClient.kt) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [knarayanareddy](https://github.com/knarayanareddy). Independently curated. |
| Format | Kotlin Android app + Python dashboard |
| Platform and availability | Android app (Kotlin, Gradle); build from source and sideload. |
| Jev's role | Routes each prompt between on-device and cloud tiers, scores destructive tool actions and prunes the tool list before the model runs. |
| Requirements | Android Studio / Gradle and an Android device; OpenRouter or Gemini key and a TypeSafe key entered in Settings. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Android developers exploring hybrid on-device/cloud agents with a cheap routing and safety layer.
- Mismatch: a Play Store app; build from source.

## How it works

`app/src/main/java/com/edgehybrid/agent/jev/JevClient.kt` calls `https://api.typesafe.ai/v1/systemone` and `JevDispatcher.kt` uses the answers for tier routing and tool guarding. Integration evidence: [`app/src/main/java/com/edgehybrid/agent/jev/JevClient.kt`](https://github.com/knarayanareddy/edge-hybrid-agent/blob/fa244902d0f5acb0eb6f3ecbbf5e25574867b5a2/app/src/main/java/com/edgehybrid/agent/jev/JevClient.kt).

## Get started

Build with Gradle, install on a device and enter keys in Settings.

```sh
git clone https://github.com/knarayanareddy/edge-hybrid-agent && cd edge-hybrid-agent
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk   # then add keys in Settings
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture spec: [github.com/knarayanareddy/edge-hybrid-agent/blob/fa244902d0f5acb0eb6f3ecbbf5e25574867b5a2/SPEC.md](https://github.com/knarayanareddy/edge-hybrid-agent/blob/fa244902d0f5acb0eb6f3ecbbf5e25574867b5a2/SPEC.md)

## Limits and data handling

Prompts and tool calls go to TypeSafe and the chosen cloud provider. Tuned for Snapdragon 8 Gen 2-class devices. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit fa244902d0f5](https://github.com/knarayanareddy/edge-hybrid-agent/tree/fa244902d0f5acb0eb6f3ecbbf5e25574867b5a2). Inspected the README, licence status (no licence file) and `app/src/main/java/com/edgehybrid/agent/jev/JevClient.kt` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
