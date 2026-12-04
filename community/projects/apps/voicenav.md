# voicenav by Lucas Young (operate a Mac by voice through a router: fixed intents, saved routines, Jev, then Claude computer use)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

Voice control for the whole Mac: local streaming Whisper feeds a router that tries fixed intents first, then routines learned from Claude's own successful runs, then Jev picking one control or routine from the front window's accessibility tree in about 0.2 s, and only then Claude computer use. On the author's 32-case bench Jev got 30 exact with no wrong actions at a 186 ms median against Claude's 1,501 ms. Run and decision logs feed routine promotion and labelled examples for the Jev tier, with eval harnesses for every tier.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Giant-Leap-ai/voicenav) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Giant-Leap-ai/voicenav#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build; you pay your own Anthropic and TypeSafe usage. Checked 2026-12-04. |
| Jev evidence | [`voicenav/jev.py`](https://github.com/Giant-Leap-ai/voicenav/blob/8eec4a6c11a229110804ba92e24a3ebb1b107628/voicenav/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Lucas Young (Giant-Leap-ai)](https://github.com/Giant-Leap-ai). Independently curated. |
| Format | Python CLI app + Swift helper |
| Platform and availability | macOS (Python 3.12 + Swift accessibility helper); build from source. |
| Jev's role | The fast decision tier: picks a control or saved routine from the accessibility tree, with a confidence threshold before falling back to Claude. |
| Requirements | macOS with Accessibility, Screen Recording and Microphone permissions; Python 3.12; Swift; an Anthropic API key and a TypeSafe (or OpenRouter) key for the Jev tier. |
| License | [MIT](https://github.com/Giant-Leap-ai/voicenav/blob/8eec4a6c11a229110804ba92e24a3ebb1b107628/LICENSE) |

## When to use

- Hands-free Mac use, or a worked example of routing cheap-first between rules, Jev and a computer-use agent.
- Mismatch: Windows or Linux; it relies on macOS accessibility APIs.

## How it works

`voicenav/jev.py` sends the front window's controls and saved routines to `https://api.typesafe.ai/v1/systemone` (default model `jev-latest`; OpenRouter is an alternative backend) and acts when the confidence clears the threshold. Integration evidence: [`voicenav/jev.py`](https://github.com/Giant-Leap-ai/voicenav/blob/8eec4a6c11a229110804ba92e24a3ebb1b107628/voicenav/jev.py).

## Get started

Install with pip in a virtualenv, build the accessibility helper and run the check.

```sh
git clone https://github.com/Giant-Leap-ai/voicenav.git && cd voicenav
python3.12 -m venv .venv && .venv/bin/pip install -e '.[all]'
swift build -c release --package-path axhelper
export ANTHROPIC_API_KEY=...  TYPESAFE_API_KEY=...
.venv/bin/voicenav check && .venv/bin/voicenav listen
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results and evals: [github.com/Giant-Leap-ai/voicenav#results-at-a-glance](https://github.com/Giant-Leap-ai/voicenav#results-at-a-glance)

## Limits and data handling

Window control lists go to TypeSafe and screenshots to Anthropic when Claude is used. Bench figures are the author's own runs on a Mac Studio.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 8eec4a6c11a2](https://github.com/Giant-Leap-ai/voicenav/tree/8eec4a6c11a229110804ba92e24a3ebb1b107628). Inspected the README, LICENSE and `voicenav/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
