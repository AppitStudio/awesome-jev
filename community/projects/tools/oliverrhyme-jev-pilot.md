# jev-pilot by Oliver Rhyme (drive an Android app or a Chrome tab where code lists every possible action and Jev only picks one)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A Rust command-line program and MCP server that drives an Android phone over `adb` (with an optional on-device accessibility helper) or a Chrome tab through its own extension. Each step, code enumerates every action the current screen allows and asks Jev two questions in one request, which operation and which on-screen row, plus whether the goal is met or an error is showing, so the model cannot invent a coordinate or tap an element that is not there. Prebuilt binaries for macOS, Linux and Windows.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/OliverRhyme/jev-pilot) |
| Maintainer | [Oliver Rhyme (OliverRhyme)](https://github.com/OliverRhyme). Independently curated. |
| Format | Rust CLI + MCP server (prebuilt binaries) |
| Requirements | An Android device with USB or wireless debugging and `adb`, or Chrome with the jev-pilot extension; a TypeSafe key (`TYPESAFE_API_KEY_FILE` or `TYPESAFE_API_KEY`; default model `jev-latest`). |
| License | [MIT or Apache-2.0](https://github.com/OliverRhyme/jev-pilot/blob/061ce0d4bddc67dd40de34b19006ca3313dc9b72/LICENSE-MIT) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/client/mod.rs`](https://github.com/OliverRhyme/jev-pilot/blob/061ce0d4bddc67dd40de34b19006ca3313dc9b72/src/client/mod.rs) at the pinned commit. |

## When to use

- Driving Android apps or a browser tab with short, checkable goals where every action should come from what is actually on screen.
- Mismatch: free-form text generation, pixel-only canvases, or anyone who cannot grant `adb` or accessibility access to a device.

## How it works

`src/client/mod.rs` posts to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`, recording the resolved model version); the pilot builds the action catalog from each screen snapshot and asks `operation`, `tap_target`, `goal_met` and `is_error` as parallel heads of one request, then resolves the answer into a device or browser command. Integration evidence: [`src/client/mod.rs`](https://github.com/OliverRhyme/jev-pilot/blob/061ce0d4bddc67dd40de34b19006ca3313dc9b72/src/client/mod.rs).

## Get started

Install the prebuilt binary, point it at your TypeSafe key, check the device, then run a goal.

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/OliverRhyme/jev-pilot/releases/latest/download/jev-pilot-installer.sh | sh
export TYPESAFE_API_KEY_FILE="$HOME/.config/typesafe/api-key"
jev-pilot devices && jev-pilot observe
jev-pilot --app com.google.android.youtube "Find a video about Opus 5.5 and play it"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (install, MCP setup, browser mode): [github.com/OliverRhyme/jev-pilot/blob/061ce0d4bddc67dd40de34b19006ca3313dc9b72/README.md](https://github.com/OliverRhyme/jev-pilot/blob/061ce0d4bddc67dd40de34b19006ca3313dc9b72/README.md)
- Field notes: [github.com/OliverRhyme/jev-pilot/blob/061ce0d4bddc67dd40de34b19006ca3313dc9b72/FIELD-NOTES.md](https://github.com/OliverRhyme/jev-pilot/blob/061ce0d4bddc67dd40de34b19006ca3313dc9b72/FIELD-NOTES.md)

## Limits and data handling

Screen text, the goal and recent actions are sent to TypeSafe. The optional helper is an accessibility service that can read every screen on the device; it answers only on loopback to a per-run token. The README still notes a period when the repository was private, so the one-line installer may need the releases page. Latest tagged release is v0.1.3 (2026-09-24); the main branch was updated 2026-12-10.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 061ce0d4bddc](https://github.com/OliverRhyme/jev-pilot/tree/061ce0d4bddc67dd40de34b19006ca3313dc9b72). Inspected the README, LICENSE-MIT/LICENSE-APACHE and `src/client/mod.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
