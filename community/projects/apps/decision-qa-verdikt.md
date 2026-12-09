# Verdikt (decision-qa) by chkalofff (a local web app for asking typed questions about documents across Jev and local decision models side by side)

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

A Russian-language app (Вердикт) for putting structured decision questions (yes/no, choice, score) to documents and batches of files and getting probability distributions back. Several models run at once and their answers are compared: local LLMs via SGLang's `/v1/decisions`, Cloudflare Clef MLX conversions and a small Laya GGUF model on `/v1/systemone`, and cloud Jev from TypeSafe, which also takes image questions through a separate adapter. A model manager handles downloads, a RAM budget and API keys; the `dqa` CLI reuses the server and config packs for repeatable batch runs and downstream automation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/chkalofff/decision-qa) |
| Tags | `Source available` · `Free` · `BYOK` |
| Product homepage | [Repository README](https://github.com/chkalofff/decision-qa#readme) (source-built; no separate product site verified). |
| Pricing and access | Free download from GitHub Releases (no licence file); Jev calls are billed to your own TypeSafe account, and local models run on your hardware. Checked 2026-12-10. |
| Jev evidence | [`backend/typesafe.py`](https://github.com/chkalofff/decision-qa/blob/f6ed56863d4f21747ddc1daa3efb93f2aad60fdc/backend/typesafe.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [chkalofff](https://github.com/chkalofff). Independently curated. |
| Format | Local web app (Python backend, JS frontend) + CLI |
| Platform and availability | macOS (Apple Silicon) and 64-bit Windows release archives with installers; the app runs a local web UI at 127.0.0.1:8000, plus a `dqa` CLI. |
| Jev's role | One of several decision backends: cloud Jev (`jev-latest`, on by default once a key is saved; `jev-preview` optional) answers yes/no, choice and score questions about your material, alongside local SGLang, Clef (MLX) and Laya models for comparison. |
| Requirements | macOS on Apple Silicon or 64-bit Windows (the installer sets up Python, uv and dependencies), and a TypeSafe key for Jev; local models need enough RAM. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Teams who want to compare Jev against local decision models on their own documents and rules before automating a decision.
- Mismatch: non-Russian speakers (UI and docs are in Russian) and Linux or Intel Mac users.

## How it works

`backend/typesafe.py` sends `/api/decide` requests for the TypeSafe Jev models to `https://api.typesafe.ai/v1/systemone`, including PNG/JPEG images as assets; `backend/model_manager.py` registers the preconfigured `jev-latest` and `jev-preview` entries. Integration evidence: [`backend/typesafe.py`](https://github.com/chkalofff/decision-qa/blob/f6ed56863d4f21747ddc1daa3efb93f2aad60fdc/backend/typesafe.py).

## Get started

Download the latest release archive, run its installer, open the app in the browser and save a TypeSafe key on the Jev model card.

```sh
# download decision-qa-mac-arm64 from https://github.com/chkalofff/decision-qa/releases
cd ~/Downloads/decision-qa-mac-arm64
xattr -dr com.apple.quarantine .
./install.command   # opens http://127.0.0.1:8000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Releases: [github.com/chkalofff/decision-qa/releases](https://github.com/chkalofff/decision-qa/releases)
- Architecture: [github.com/chkalofff/decision-qa/blob/f6ed56863d4f21747ddc1daa3efb93f2aad60fdc/ARCHITECTURE.md](https://github.com/chkalofff/decision-qa/blob/f6ed56863d4f21747ddc1daa3efb93f2aad60fdc/ARCHITECTURE.md)

## Limits and data handling

Material sent to the Jev model goes to TypeSafe; local models keep data on the machine. API keys are stored in `backend/credentials.json` (chmod 600). Jev image questions are experimental and accept only static PNG/JPEG within size limits. No licence file, so treat it as source available.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit f6ed56863d4f](https://github.com/chkalofff/decision-qa/tree/f6ed56863d4f21747ddc1daa3efb93f2aad60fdc). Inspected the README, the repository root (no licence file), `backend/typesafe.py`, `backend/model_manager.py` and the v0.8.11 release listing at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
