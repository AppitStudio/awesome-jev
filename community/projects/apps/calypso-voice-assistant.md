# Calypso by Carlos Antelo (voice assistant that waits until you have really finished speaking; Jev judges completion and picks the command)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Voice-controlled assistant built on Moonshine Voice: speech recognition and her voice run on your machine, and Jev judges whether what you've said so far is a finished request (so pauses to think don't trigger half-sentence actions) and which command description fits it. Ships commands for web search, Spotify, screenshots, Reminders and other built-in macOS tools, configured in `calypso.toml`.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/anteloc/calypso-ai) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/anteloc/calypso-ai#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source (AGPL-3.0; docs CC BY-SA 4.0); you supply a TypeSafe key. Checked 2026-11-29. |
| Jev evidence | [`main.py`](https://github.com/anteloc/calypso-ai/blob/3a5dcaba8063fabdf6e7a5aa975565f50fe35ac9/main.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Carlos Antelo](https://github.com/anteloc). Independently curated. |
| Format | Python app |
| Platform and availability | macOS (command-line launch); local speech models. |
| Jev's role | Jev judges end of request and matches it to a command; local speech models do recognition and voice. |
| Requirements | macOS, Python with uv, about 550 MB of speech models on first run, and a TypeSafe API key. |
| License | [AGPL-3.0](https://github.com/anteloc/calypso-ai/blob/3a5dcaba8063fabdf6e7a5aa975565f50fe35ac9/LICENSE) |

## When to use

- Mac users who want a voice assistant that doesn't act on half a sentence.
- Mismatch: Windows or Linux; most commands use macOS tools.

## How it works

`main.py` uses `typesafe_sdk` (`TypeSafeClient` with Noul and Choice questions) to judge completion and command fit, acting only above a 0.6 threshold. Integration evidence: [`main.py`](https://github.com/anteloc/calypso-ai/blob/3a5dcaba8063fabdf6e7a5aa975565f50fe35ac9/main.py).

## Get started

Set your TypeSafe key and run the assistant with uv.

```sh
git clone https://github.com/anteloc/calypso-ai && cd calypso-ai
export TYPESAFE_API_KEY=...
uv sync
uv run calypso-cli assistant
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Config: [github.com/anteloc/calypso-ai/blob/main/calypso.toml](https://github.com/anteloc/calypso-ai/blob/main/calypso.toml)

## Limits and data handling

Transcribed requests are sent to TypeSafe; audio stays local.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 3a5dcaba8063](https://github.com/anteloc/calypso-ai/tree/3a5dcaba8063fabdf6e7a5aa975565f50fe35ac9). Inspected the README, LICENSE and `main.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
