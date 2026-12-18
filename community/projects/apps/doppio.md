# Doppio

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Full-duplex macOS voice desktop agent that listens while speaking, using Jev (`jev-1.14.0`) to pick visible UI controls and batched visual decisions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bigai-nlco/Doppio) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/bigai-nlco/Doppio#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-18. |
| Jev evidence | [`doppio/providers/choices.py`](https://github.com/bigai-nlco/Doppio/blob/645944a2e49913419a1b31e503e4c9c8bd975eaf/doppio/providers/choices.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [bigai-nlco](https://github.com/bigai-nlco). Independently curated. |
| Format | macOS desktop agent (Python + Swift/macOS helper, MIT) |
| Platform and availability | macOS |
| Jev's role | Selects visible desktop controls and batched visual choices (`jev-1.14.0` via TypeSafe API, with optional OpenRouter or local GS1 server); separate reasoning, ASR, and TTS models handle conversation and planning. |
| Requirements | macOS, Python, `DOPPIO_DECISION_KEY` (TypeSafe API key) plus reasoning, ASR, and TTS endpoints configured in `config/credentials.yaml`. |
| License | [MIT](https://github.com/bigai-nlco/Doppio/blob/645944a2e49913419a1b31e503e4c9c8bd975eaf/LICENSE) |

## When to use

- Running a voice-first macOS desktop agent that can be interrupted mid-reply and re-check the current window.
- Separating fast typed control selection (Jev) from slower conversational reasoning and speech models.

## How it works

`doppio/providers/choices.py` posts batched text and optional image decision questions (with `TypeSafe-Danger-Zone-Images: true` when screenshots are enabled) to the configured System One endpoint. `config/credentials.example.yaml` defaults the `decision` block to `jev-1.14.0` at `https://api.typesafe.ai/v1` (with OpenRouter `typesafe/jev-1.14` mapping in `doppio/config.py` and an optional commented local GS1 server). Separate models handle reasoning (`gpt-6.1-terra` in the example), ASR, and TTS. Integration evidence: [`doppio/providers/choices.py`](https://github.com/bigai-nlco/Doppio/blob/645944a2e49913419a1b31e503e4c9c8bd975eaf/doppio/providers/choices.py).

## Get started

Clone the repository on macOS, copy `config/credentials.example.yaml` to `config/credentials.yaml`, and follow the Quick start in `README.md`.

```sh
git clone https://github.com/bigai-nlco/Doppio.git
cd Doppio
cp config/credentials.example.yaml config/credentials.yaml
# Fill in DOPPIO_DECISION_KEY and reasoning/ASR/TTS settings per README.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README and Vimeo gallery: [github.com/bigai-nlco/Doppio/blob/645944a2e49913419a1b31e503e4c9c8bd975eaf/README.md](https://github.com/bigai-nlco/Doppio/blob/645944a2e49913419a1b31e503e4c9c8bd975eaf/README.md)
- Credentials template: [github.com/bigai-nlco/Doppio/blob/645944a2e49913419a1b31e503e4c9c8bd975eaf/config/credentials.example.yaml](https://github.com/bigai-nlco/Doppio/blob/645944a2e49913419a1b31e503e4c9c8bd975eaf/config/credentials.example.yaml)

## Limits and data handling

Desktop automation requires macOS Accessibility and Screen Recording permissions and sends window context (and screenshots when `images: true`) to the configured decision and reasoning providers. Local GS1 is an optional non-TypeSafe alternative. Not installed or run on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 645944a2e499](https://github.com/bigai-nlco/Doppio/tree/645944a2e49913419a1b31e503e4c9c8bd975eaf). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
