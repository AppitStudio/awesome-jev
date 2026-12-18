# mbc2

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Self-hosted Rust GUI and CLI video censor and auto-cutter that scores video frames with Jev (`typesafe/jev-1.16` default) and trims flagged shots with FFmpeg.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Khalil-Alturk/mbc2) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Khalil-Alturk/mbc2#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-18. |
| Jev evidence | [`src/config.rs`](https://github.com/Khalil-Alturk/mbc2/blob/3deb9f9c72ee96a0e3b6f10f887da827fe722829/src/config.rs) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Khalil-Alturk](https://github.com/Khalil-Alturk). Independently curated. |
| Format | Desktop GUI and CLI (Rust + FFmpeg, MIT) |
| Platform and availability | Windows, macOS, and Linux (prebuilt releases or Cargo build) |
| Jev's role | Evaluates plain-English scene rules on sampled video frames (defaults to `typesafe/jev-1.16` via OpenRouter, with direct TypeSafe `jev-latest` and optional Google Gemini Decision 2). |
| Requirements | FFmpeg, Rust toolchain (or GitHub Release binary), and `OPENROUTER_API_KEY` or `TYPESAFE_API_KEY` (or `GEMINI_API_KEY` if switching providers). |
| License | [MIT](https://github.com/Khalil-Alturk/mbc2/blob/3deb9f9c72ee96a0e3b6f10f887da827fe722829/LICENSE) |

## When to use

- Filtering unwanted scenes (nudity, gore, custom rules) out of local MP4/MKV videos non-destructively with FFmpeg.
- Reviewing frame-level probability scores and adjusting cut thresholds from a local score cache.

## How it works

`mbc2` samples frames with FFmpeg, sends them with user-editable plain-English criteria to a decision model (`src/config.rs` defaults to `Provider::OpenRouter` with `typesafe/jev-1.16`, and also supports direct `Provider::TypeSafe` with `jev-latest` or optional `Provider::Gemini` with `gemini-decision-2`), caches per-frame scores, snaps cuts to shot boundaries, and writes `<name>.clean.mp4` without modifying the original file. Integration evidence: [`src/config.rs`](https://github.com/Khalil-Alturk/mbc2/blob/3deb9f9c72ee96a0e3b6f10f887da827fe722829/src/config.rs).

## Get started

Download a release binary or build from source with Cargo, ensure `ffmpeg` is on `PATH`, and set `OPENROUTER_API_KEY` or `TYPESAFE_API_KEY`.

```sh
git clone https://github.com/Khalil-Alturk/mbc2.git
cd mbc2
cargo build --release
export OPENROUTER_API_KEY="your-key"
./target/release/mbc2-cli --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/Khalil-Alturk/mbc2/blob/3deb9f9c72ee96a0e3b6f10f887da827fe722829/README.md](https://github.com/Khalil-Alturk/mbc2/blob/3deb9f9c72ee96a0e3b6f10f887da827fe722829/README.md)
- Example criteria file: [github.com/Khalil-Alturk/mbc2/blob/3deb9f9c72ee96a0e3b6f10f887da827fe722829/criteria.example.json](https://github.com/Khalil-Alturk/mbc2/blob/3deb9f9c72ee96a0e3b6f10f887da827fe722829/criteria.example.json)

## Limits and data handling

Sampled video frames are uploaded to OpenRouter, TypeSafe, or Gemini depending on your selected provider. Author-reported ~$0.07/episode cost was not independently measured. Gemini Decision 2 is an optional non-TypeSafe provider.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 3deb9f9c72ee](https://github.com/Khalil-Alturk/mbc2/tree/3deb9f9c72ee96a0e3b6f10f887da827fe722829). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
