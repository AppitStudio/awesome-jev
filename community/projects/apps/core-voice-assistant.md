# Core (jarvis-core-assistant)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Mac voice assistant (Hey Core or right Option) that controls apps, volume, media and system settings; TypeSafe Jev makes every command decision in one call, and Fish Audio voices speak replies.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/henryklunaris/jarvis-core-assistant) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/henryklunaris/jarvis-core-assistant](https://github.com/henryklunaris/jarvis-core-assistant) — source repository; run from source. |
| Pricing and access | Free source build (MIT). Needs your own TypeSafe key; conversations can use Fish Audio and your Claude or ChatGPT plan or OpenRouter. Provider calls may cost money. Checked 2026-12-27. |
| Jev evidence | [decisions.py](https://github.com/henryklunaris/jarvis-core-assistant/blob/02cb91f9377c7dcddd204e40f215cd7b742fd713/decisions.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [henryklunaris](https://github.com/henryklunaris). Independently curated. |
| Format | macOS voice assistant (Python) |
| Platform and availability | macOS Sequoia and Tahoe only; controls the Mac through AppleScript and the Keychain. |
| Jev's role | One Jev call asks every question at once (category, whether the request is compound, target, app, action, volume level and so on), and code ignores answers that do not apply. |
| Requirements | macOS; TYPESAFE_API_KEY; optional Fish Audio, OpenRouter, Anthropic or OpenAI keys, or a Claude/ChatGPT plan. |
| License | [MIT](https://github.com/henryklunaris/jarvis-core-assistant/blob/02cb91f9377c7dcddd204e40f215cd7b742fd713/LICENSE) |

## When to use

- You want hands-free Mac control with typed decisions.
- You want an example of one Jev call answering many questions at once.

## How it works

Local Whisper transcribes command speech, Jev returns typed answers for all decision questions in one request, and code maps them to AppleScript actions.

## Get started

See the README for installation and setup. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/henryklunaris/jarvis-core-assistant/blob/02cb91f9377c7dcddd204e40f215cd7b742fd713/README.md)
- Jev integration: [decisions.py](https://github.com/henryklunaris/jarvis-core-assistant/blob/02cb91f9377c7dcddd204e40f215cd7b742fd713/decisions.py)

## Limits and data handling

Command text goes to TypeSafe. Dictation and conversations send voice to Fish Audio, and conversation text goes to the chosen model provider.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 02cb91f9377c](https://github.com/henryklunaris/jarvis-core-assistant/tree/02cb91f9377c7dcddd204e40f215cd7b742fd713). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
