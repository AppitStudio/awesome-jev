# Apple Maps, same task by Aarzu Gupta (Jev and GPT-6.2 Sol each drive Apple Maps in an iPhone Simulator)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Benchmark harness where Jev (Choice and Box questions) and GPT-6.2 Sol get the same screenshot, accessibility tree and legal actions and drive Apple Maps in a local iPhone Simulator through a two-turn walking-directions task. In the saved run both got the way there right, Jev failed the way back by declaring done too early, and Jev was much faster and cheaper; on a single saved decision and on five pointing tasks both matched. Traces, a Streamlit replay and the build notes are included; the README says these are single runs, not a held-out batch.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AarzuGupta/Jev-App-Navigation) |
| Maintainer | [Aarzu Gupta (AarzuGupta)](https://github.com/AarzuGupta). Independently curated. |
| Format | Python harness (uv) + Appium |
| Requirements | macOS with Xcode 16.4+ and an iOS 18 simulator, uv, Node 24 and Appium 4 (XCUITest driver); TypeSafe and OpenAI API keys. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/mapsagent/models/typesafe_io.py`](https://github.com/AarzuGupta/Jev-App-Navigation/blob/1ad86671e1ac529cad8c0d60a4973acc0401422e/src/mapsagent/models/typesafe_io.py) at the pinned commit. |

## When to use

- People exploring whether a fast decision model can drive a phone app step by step, and where it fails.
- Mismatch: a general mobile agent; one app, one route.

## How it works

`src/mapsagent/models/typesafe_io.py` wraps the TypeSafe Python SDK; `src/mapsagent/walkthrough.py` and `notree.py` send `Choice` questions over the legal actions and `Box` questions with the screenshot (`jev-1.14.0`). Integration evidence: [`src/mapsagent/models/typesafe_io.py`](https://github.com/AarzuGupta/Jev-App-Navigation/blob/1ad86671e1ac529cad8c0d60a4973acc0401422e/src/mapsagent/models/typesafe_io.py).

## Get started

Sync, set keys, prepare the simulator, then run the Jev agent and the replay app.

```sh
git clone https://github.com/AarzuGupta/Jev-App-Navigation && cd Jev-App-Navigation
uv sync
cp .env.example .env   # TYPESAFE_API_KEY, OPENAI_API_KEY, SIMULATOR_UDID
uv run mapsagent prepare
uv run mapsagent run --agent jev_choice
uv run streamlit run src/mapsagent/replay/app.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Build notes: [github.com/AarzuGupta/Jev-App-Navigation/blob/main/build_notes.md](https://github.com/AarzuGupta/Jev-App-Navigation/blob/main/build_notes.md)

## Limits and data handling

Screenshots and accessibility trees go to TypeSafe and OpenAI. One run each on a development route. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 1ad86671e1ac](https://github.com/AarzuGupta/Jev-App-Navigation/tree/1ad86671e1ac529cad8c0d60a4973acc0401422e). Inspected the README, licence status (no licence file) and `src/mapsagent/models/typesafe_io.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
