# Open Skydive by AzizMuminov (voice agent for macOS where a decision model, Jev by default, picks every step)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

A prototype voice agent for Apple-silicon Macs: you speak, Whisper transcribes on your Mac, and Jev picks each step as a typed answer (yes/no, one option, a level, or a box on the screenshot), with no chat model and no keyword rules. Actions run in front of you with the real mouse and keyboard, and a large gold pointer shows where it is working. The README lists the phrases it handles and reports 48 of 49 unseen test commands done correctly.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AzizMuminov/open-skydive) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/AzizMuminov/open-skydive#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build with no LICENSE file; Jev runs through OpenRouter on your own key. A `--local` mode runs an open decision model on your Mac instead. Checked 2026-12-17. |
| Jev evidence | [`decide.py`](https://github.com/AzizMuminov/open-skydive/blob/19b1858c97e3f45b9fa6d4cd88edebff0d41f4eb/decide.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [AzizMuminov](https://github.com/AzizMuminov). Independently curated. |
| Format | Python CLI voice agent |
| Platform and availability | macOS on Apple silicon (Whisper on MLX); Python 3.13 with uv. |
| Jev's role | Decider: Jev (`typesafe/jev-1.14` via OpenRouter's Decisions API, the default) chooses every action from options the code lists. `--local` swaps in an open decision model on the Mac. |
| Requirements | Apple-silicon Mac, uv and Python 3.13, an OpenRouter key in the Keychain (or `OPENROUTER_API_KEY`), and Screen Recording, Accessibility and Microphone permissions for your terminal. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- You want to try voice control of your Mac where every step is a visible, typed decision.
- Mismatch: if screen contents must not leave your Mac (use `--local`), or you need a finished product; the README calls it a prototype.

## How it works

`decide.py` posts each question to OpenRouter's `/api/v1/decisions` with `typesafe/jev-1.14` by default (any server with the same API can be set); `agent.py` turns the answer into a mouse or keyboard action. Integration evidence: [`decide.py`](https://github.com/AzizMuminov/open-skydive/blob/19b1858c97e3f45b9fa6d4cd88edebff0d41f4eb/decide.py).

## Get started

Clone, create the virtual environment, store your OpenRouter key in the Keychain and run with `--voice`.

```sh
git clone https://github.com/AzizMuminov/open-skydive.git && cd open-skydive
uv venv --python 3.13 .venv && uv pip install --python .venv/bin/python -r requirements.txt
security add-generic-password -a "$USER" -s openrouter-api-key -w
.venv/bin/python agent.py --voice
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Demo video: [github.com/AzizMuminov/open-skydive/blob/19b1858c97e3f45b9fa6d4cd88edebff0d41f4eb/docs/demo.mp4](https://github.com/AzizMuminov/open-skydive/blob/19b1858c97e3f45b9fa6d4cd88edebff0d41f4eb/docs/demo.mp4)
- Privacy details: [github.com/AzizMuminov/open-skydive/blob/19b1858c97e3f45b9fa6d4cd88edebff0d41f4eb/README.md#privacy](https://github.com/AzizMuminov/open-skydive/blob/19b1858c97e3f45b9fa6d4cd88edebff0d41f4eb/README.md#privacy)

## Limits and data handling

With Jev, each command sends on-screen text, app names, selected text and a screenshot of the main display to OpenRouter and on to TypeSafe (the README's Privacy section lists exactly what). It operates the real mouse and keyboard. Test results are the author's offline tests. No LICENSE file, so no open-source license is granted.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit 19b1858c97e3](https://github.com/AzizMuminov/open-skydive/tree/19b1858c97e3f45b9fa6d4cd88edebff0d41f4eb). Inspected the README, repository root (no LICENSE file), `decide.py` and `agent.py` at the pinned commit; not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
