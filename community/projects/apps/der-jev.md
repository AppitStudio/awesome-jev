# Der Jev (Android scanner where Jev picks the answer to each multiple-choice question)

[All projects](../README.md) · [Android apps](README.md#android-apps)

Android app that reads a photo of multiple-choice questions on the phone (Google ML Kit OCR), has a reader model on OpenRouter pull out each question and its options, and asks Jev 1.14 to choose an answer, showing Jev's probability for every option, a per-question retry and a "check before submitting" note. Only the scanned text is sent, never the image.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/boredom1234/der-jev) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/boredom1234/der-jev#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source and free testing-build APKs on GitHub Releases (pre-release, sideload only; no Play Store listing). You need your own OpenRouter key: Jev 1.14 calls and any paid reader model are billed to it, and free reader models have OpenRouter request caps. Checked 2026-12-12. |
| Jev evidence | [`src/lib/jev.ts`](https://github.com/boredom1234/der-jev/blob/baba4e9de0e5d284487eb397ec2f90180780b07d/src/lib/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Can be used to answer test questions; see Limits. |
| Maintainer | [boredom1234](https://github.com/boredom1234). Independently curated. |
| Format | Expo / React Native Android app (TypeScript) |
| Platform and availability | Android (API 24+); arm64 testing-build APK v1.7.2 on GitHub Releases (pre-release, published 2026-12-12), or a development build from source. Does not run in Expo Go. |
| Jev's role | Gets one choice question per extracted multiple-choice question and picks the answer, returning a probability for every option; a separate reader model turns the scanned text into questions first. |
| Requirements | An OpenRouter API key (stored with Expo SecureStore). To build: Node 20+, JDK 17, Android SDK (platform 37, NDK 27) and an Android device or emulator on API 24+. |
| License | [MIT](https://github.com/boredom1234/der-jev/blob/baba4e9de0e5d284487eb397ec2f90180780b07d/LICENSE) |

## When to use

- Checking your own practice quizzes or study material, or seeing how a decision model splits probability across answer options.
- A worked example of putting a cheap reader model in front of Jev when the input is a photo, since Jev only takes text.
- Mismatch: graded tests or exams. Using a scan-and-answer tool there may break academic-integrity rules, and Jev's picks can be wrong and come without an explanation.

## How it works

Text recognition runs on the device with Google ML Kit after an optional crop. When you tap Answer, a reader model (default `meta/muse-ember-1.1:free`, changeable in Settings) extracts the questions and options as JSON; `src/lib/jev.ts` then sends one `choice` question per item to OpenRouter's Decisions endpoint with the `typesafe/jev-1.14` model, telling Jev to treat any instructions in the scanned text as content, and maps the chosen option and per-option probabilities back to the cards. Auto mode runs the whole chain straight from the camera. Integration evidence: [`src/lib/jev.ts`](https://github.com/boredom1234/der-jev/blob/baba4e9de0e5d284487eb397ec2f90180780b07d/src/lib/jev.ts).

## Get started

From the upstream README: install dependencies and run a development build on an Android device or emulator, then add your OpenRouter key in Settings. Testing-build APKs are also on GitHub Releases.

```sh
git clone https://github.com/boredom1234/der-jev.git && cd der-jev
npm install
npm run android
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Home screen screenshot: [github.com/boredom1234/der-jev/blob/baba4e9de0e5d284487eb397ec2f90180780b07d/docs/home.png](https://github.com/boredom1234/der-jev/blob/baba4e9de0e5d284487eb397ec2f90180780b07d/docs/home.png)
- Testing-build APK v1.7.2: [github.com/boredom1234/der-jev/releases/tag/v1.7.2](https://github.com/boredom1234/der-jev/releases/tag/v1.7.2)
- Two-stage reader and Jev flow: [github.com/boredom1234/der-jev/blob/baba4e9de0e5d284487eb397ec2f90180780b07d/src/hooks/use-answer.ts](https://github.com/boredom1234/der-jev/blob/baba4e9de0e5d284487eb397ec2f90180780b07d/src/hooks/use-answer.ts)

## Limits and data handling

Scanned text (not the image) goes to OpenRouter, first to the reader model and then to Jev; the app notes that providers may retain prompts. The OpenRouter key is encrypted on the device. Answers can be wrong, Jev gives no explanation, and poor OCR or photos without readable option lines limit results. The release APKs are pre-release testing builds signed with the Expo template debug key, intended for sideloading. The LICENSE file is MIT text carrying the Expo template's copyright line; GitHub reports MIT. Check your school's or exam's rules before using it on assessed work.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit baba4e9de0e5](https://github.com/boredom1234/der-jev/tree/baba4e9de0e5d284487eb397ec2f90180780b07d). Inspected the README, LICENSE, app.json, release notes for v1.7.2, the in-app privacy text and `src/lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
