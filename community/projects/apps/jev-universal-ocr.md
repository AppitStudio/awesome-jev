# Jev Universal OCR (Android 11+ chat copilot that reads chats with on-device OCR and uses Jev to judge intent and rank replies)

[All projects](../README.md) · [Android apps](README.md#android-apps)

An Android fork of jev-chat/jev-chat-jarvis that reads the visible chat with bundled offline ML Kit OCR (so it works where the accessibility tree is empty), shows the exact recognised conversation for one-tap correction, and suggests ranked replies in your tone per contact. It only appears on apps you allowlist, runs on manual trigger, and never sends a message for you.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/qhp54457-lang/jev-universal-ocr) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/qhp54457-lang/jev-universal-ocr#readme) (source-built; no separate product site verified). |
| Pricing and access | Free APK on [GitHub Releases](https://github.com/qhp54457-lang/jev-universal-ocr/releases) (v1.4.2, 2026-12-14) or build from MIT source. Bring your own judge key (OpenRouter by default, or TypeSafe direct, Vercel AI Gateway, OpenCode Zen, Bocha or a custom endpoint) and a reply-model key; provider charges apply. Checked 2026-12-14. |
| Jev evidence | [`app/src/main/java/com/jev/probe/core/Prefs.kt`](https://github.com/qhp54457-lang/jev-universal-ocr/blob/2728f9723cbcf5b72849a56c43fbce7018382ee3/app/src/main/java/com/jev/probe/core/Prefs.kt) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [qhp54457-lang](https://github.com/qhp54457-lang). Independently curated. |
| Format | Android app (Kotlin) |
| Platform and availability | Android 11+ (arm64-v8a) APK; sideloaded, not on Google Play. |
| Jev's role | Judge: Jev (`typesafe/jev-1.13` on OpenRouter by default, `jev-latest` with TypeSafe direct) judges the conversation's intent and ranks candidate replies; a separate OpenAI-compatible model you configure writes the reply drafts. |
| Requirements | Android 11+ arm64 device with accessibility permission; a judge key and a reply-model key. |
| License | [MIT](https://github.com/qhp54457-lang/jev-universal-ocr/blob/2728f9723cbcf5b72849a56c43fbce7018382ee3/LICENSE) |

## When to use

- People who want reply suggestions in chat apps like WeChat that expose no accessibility text, with a visible preview of exactly what gets sent.
- Mismatch: automated messaging; it never auto-sends, and it needs broad accessibility and screenshot permissions you should be comfortable granting.

## How it works

`Prefs.kt` defines the judge routes (OpenRouter `typesafe/jev-1.13` by default; TypeSafe `jev-latest`; Vercel `typesafe-ai/jev`; Zen `jev-1.13`), and `jev/JudgeClient.kt` sends the OCR'd conversation as state with typed questions. Screenshots stay on the device; only recognised text is sent. Integration evidence: [`app/src/main/java/com/jev/probe/core/Prefs.kt`](https://github.com/qhp54457-lang/jev-universal-ocr/blob/2728f9723cbcf5b72849a56c43fbce7018382ee3/app/src/main/java/com/jev/probe/core/Prefs.kt).

## Get started

Install the release APK, grant the accessibility permission, choose allowlisted apps and add keys in Settings.

```sh
# download the APK from https://github.com/qhp54457-lang/jev-universal-ocr/releases
# or build from source:
./gradlew assembleRelease
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- English README: [github.com/qhp54457-lang/jev-universal-ocr/blob/2728f9723cbcf5b72849a56c43fbce7018382ee3/README.en.md](https://github.com/qhp54457-lang/jev-universal-ocr/blob/2728f9723cbcf5b72849a56c43fbce7018382ee3/README.en.md)
- Privacy policy: [github.com/qhp54457-lang/jev-universal-ocr/blob/2728f9723cbcf5b72849a56c43fbce7018382ee3/PRIVACY.md](https://github.com/qhp54457-lang/jev-universal-ocr/blob/2728f9723cbcf5b72849a56c43fbce7018382ee3/PRIVACY.md)
- Releases: [github.com/qhp54457-lang/jev-universal-ocr/releases](https://github.com/qhp54457-lang/jev-universal-ocr/releases)

## Limits and data handling

Recognised chat text (not screenshots) goes to the judge and reply endpoints you configure; per PRIVACY.md there is no author relay server. Requires an accessibility service with screenshot capability. Derivative of the listed jev-chat/jev-chat-jarvis (MIT; NOTICE kept); not endorsed by the original authors. Created 2026-12-14.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 2728f9723cbc](https://github.com/qhp54457-lang/jev-universal-ocr/tree/2728f9723cbcf5b72849a56c43fbce7018382ee3). Inspected the README, LICENSE status and `app/src/main/java/com/jev/probe/core/Prefs.kt` at the pinned commit; nothing was installed or run on the review host. The APK was not installed. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
